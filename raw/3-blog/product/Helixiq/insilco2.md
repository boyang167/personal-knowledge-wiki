---
title: "In Silico 算法实现手册：接口、边界与验收"
description: "配套研究文档，按连续章节说明各模块的输入输出、实现边界与验收要点；区分直接实现、工具封装、只读与抽象实现。"
category: 生物制药
date: 2026-12-07
readTime: 45 分钟
icon: 🧬
featured: false
draft: false
---

这份手册是 [《In Silico 算法与应用：从抗体候选评估到测序质控》](./insilico.md) 的实现侧配套文档。

| 文档 | 侧重点 |
| --- | --- |
| 研究文档 | 业务背景、科学问题与算法原理 |
| 本手册 | 模块输入 / 输出、实现边界、验收用例与可移植伪代码 |

手册按连续章节编号：第 2 节写实现契约（`2.1`–`2.22`），第 4 节用相同尾号给出伪代码（`4.1`–`4.22`）。查阅实现类型时，可直接打开 [实现类型速查](#5-实现类型速查)。

**如何使用本手册**

- **直接实现**：用公式或伪代码复现明确的计算行为。
- **工具封装**：固定工具版本、输入规范和输出解析规则。
- **只读**：分析既有数据或解析已有报告，不生成替换序列或工程候选。
- **抽象实现**：用非生物符号说明通用算法结构，避免接出生物候选生成闭环。

> 文中示例只用于检验代码行为，不代表生产输出，也不能替代实验验证。除注明的源码核对外，项目事实以研究文档为准，未验证线上配置；公开模型名称或架构 ≠ 已具备可替换权重、特征顺序与校准数据。

## 1. 接口与坐标约定

- **计算层职责：** 输入校验 → 标准化 → 计算 → 结构化输出。HTTP、文件上传、队列与报告渲染放在调用层。
- **统一返回：** `{status, result, warnings, provenance}`。`provenance` 记录算法、工具、数据、模型版本与关键参数。区分 `no_hit`、`insufficient_data`、`unsupported_input` 与执行失败；缺失值不用 `0` 冒充。
- **坐标约定：** 内部区间统一为 0-based 半开 `[start, end)`。GFF / BLAST 的 1-based 闭区间在入口转换为 `[min(a,b)-1, max(a,b))`；方向单独存储。抗体标准编号的插入码与原序列索引分别保存。
- **验收分层：** 小样例检查公式与边界；参考结果对拍检查工具列名、单位、阈值、排序与浮点容差。能跑通新实现 ≠ 与旧版逐值兼容。

## 2. 算法实现契约

每一小节固定给出：**实现方式**、**输入**、**输出**、说明正文与 **验收**。只读 / 抽象路径刻意切断生物候选生成；工具封装路径以「版本钉扎 + 解析契约」为主，不重写工具内部算法。

### 2.1 成对序列比对：Needleman–Wunsch / Gotoh / Smith–Waterman

- **实现方式：** 直接实现
- **输入：** 两个符号串、替换分函数、缺口开罚和延伸罚（均传正值）。
- **输出：** 分数、对齐串、原始区间；有多个最优解时约定回溯优先级。

使用 M（配对）、X（消耗 A）、Y（消耗 B）三张状态表。约定长度 k 的缺口罚分是 open + (k-1)*extend，且相邻两个方向相反的缺口不直接切换。

全局比对初始化 M[0,0]=0，首列仅 X[i,0] 合法，首行仅 Y[0,j] 合法，其余不可达设 -∞。递推如下：

```text
M[i,j] = max(M[i-1,j-1], X[i-1,j-1], Y[i-1,j-1]) + sub(A[i-1], B[j-1])
X[i,j] = max(M[i-1,j] - open, X[i-1,j] - extend)
Y[i,j] = max(M[i,j-1] - open, Y[i,j-1] - extend)
```

全局从右下角最高分状态回溯；局部版对递推加 max(0, ...)，从全表最大分回溯，到零停止。Needleman–Wunsch 线性缺口版用一张表、三个方向。只求分数可滚动保存行；要对齐串则保留回溯信息。

**验收：** 匹配 +2、错配 -1、开罚 3、延伸 1 时，AC 对 AC 得 4；AC 全局对空串得 -4；TTAC 与 ACGG 局部最佳为 AC、得 4。原项目缺口设置需另核。

### 2.2 BLASTP 局部相似性搜索

- **实现方式：** 工具封装
- **输入：** 蛋白查询 FASTA、已建索引的蛋白库、筛选条件。
- **输出：** 逐 HSP（局部高分片段）命中表。

用 BLAST+ 的 `makeblastdb` 构建蛋白库，再调用 `blastp`；固定库版本、矩阵、低复杂度过滤和 E-value。种子命中、延伸与统计评分由工具完成，无需重写。

结构化解析字段：`qseqid`、`sseqid`、`pident`、`length`、`qlen`、`qstart`、`qend`、`sstart`、`send`、`evalue`、`bitscore`。同一性百分比、对齐列数、查询覆盖率分开计算。单 HSP 查询覆盖率 = 查询跨度 / `qlen`；多 HSP 汇总覆盖率须先对区间求并集。

先做业务过滤，再确定性排序并取 Top K。业务侧 Top K 与工具端截断不要混用。

**验收：** 用已有的非敏感蛋白数据验证同一性/覆盖率阈值、部分命中、多 HSP 以及合法无命中。这里不把命中进一步转成 DNA 片段复用方案。

### 2.3 Profile HMM 与抗体编号

- **实现方式：** 工具封装
- **输入：** 已有蛋白序列、HMM 库、编号方案。
- **输出：** 结构域命中、链型、逐残基编号、FR/CDR 区间。

hmmscan 使用带匹配、插入、删除状态的 profile HMM 扫描通用域；主表和域表分别保留序列级与域级置信度。固定 HMM 库及版本。

抗体编号走 ANARCI。选定 IMGT、Kabat、Chothia 或 AHo 后，保留 (chain_id, original_index, scheme, position, insertion_code, residue)。域起始偏移与插入位要进入坐标回映射。

用与编号方案匹配的区域定义表标注 FR/CDR，不按原始序列固定偏移切割；不同方案的编号不可直接比较。

**验收：** 一个带插入码的已有编号样本应能逐残基回写；无域与多个域应明确区分。种系指派若未启用或无数据库，返回缺失。

### 2.4 OAS 位置频率与 OASis 九肽

- **实现方式：** 直接实现（只读）
- **输入：** 已有抗体序列、标准编号、参考计数表及九肽供体统计。
- **输出：** 每位点频率、每窗口流行度、通过阈值的窗口比例。

按链型或原文已定义的参考分层，计算 count(分组, 编号, 残基) / count(分组, 编号, 全部有效残基)。分母为零时该位点记不可用。

对长度 L≥9 的序列取 L-8 个重叠窗口。流行度=检出该窗口的去重供体数 / 总供体数，不是序列出现次数。相同窗口在输入中重复出现时仍按出现位置分别计分。

Identity=达到流行度门槛的窗口数 / 可判定窗口数，同时返回全窗口数和未判定数。只有数据库明确保证「未收录等于未检出」时，才把查无记录计为零并纳入分母。原文 10% 对应以比例传参的 0.10；Percentile 另需固定临床参照分布。

**验收：** 两个窗口流行度 0.10 和 0.05，阈值 0.10，Identity 为 0.5。短于 9 或全部无法判定时返回不可用。

### 2.5 Sapiens / RoBERTa 掩码语言模型

- **实现方式：** 只读接口
- **输入：** 固定参考序列、链型和已批准的模型报告。
- **输出：** 原始残基的模型分数及位点映射，不产出替换序列。

MLM 的基本契约是「上下文 → 位点上的类别分布」，报告里要区分原始数值是 logits、概率还是其他分数。

保存模型、词表、链型和位置映射版本；解析原始残基对应分数，并将无法映射的位置标为缺失。不得把单点模型分数解释成实验免疫原性。

**验收：** 构造含特殊 token、填充位和原序列位置的报告夹具，确认特殊 token 不参与统计。原文未确认的冻结策略及生物替换搜索不纳入复现。

### 2.6 netMHCIIpan 肽–MHC-II 预测结果解析

- **实现方式：** 只读工具封装
- **输入：** 对已存在材料生成的工具报告及固定等位基因面板。
- **输出：** 肽段、核心、等位基因、EL/BA %Rank 和风险分层。

锁定 netMHCIIpan 版本，保存模式、面板和报告原始行。按列名分别解析 EL/BA，不将二者分数混用；%Rank 越小代表该工具下相对更靠前，不是患者免疫反应概率。

恢复肽段在原始序列的坐标。按策略打标签时先给边界归属定义；例如门槛为 2、10 百分点，定义 ≤2 为强、(2,10] 为弱。参考库命中作为独立注释保留，不把自身肽命中当成无免疫风险。

**验收：** 夹具包含秩 2、10 和 10.01；测试非法等位基因、缺失 EL/BA 列和同一肽在多处出现。不提供降低免疫识别的序列改造步骤。

### 2.7 翻译后修饰预测（MusiteDeep 路线）

- **实现方式：** 工具封装
- **输入：** 已有蛋白序列、位点及任务标签。
- **输出：** 逐位点逐标签的预测分数。

用模型支持的残基类型生成待测位置。对原文的 33 残基窗口模型取中心位点两侧各 16 位；端点填充符和字符编码必须匹配模型工件。

批量调用已训练模型；核心是多尺度卷积抽取窗口特征、胶囊层组合特征，再按任务头输出。逐标签取模型指定的激活和阈值，不假定输出互斥。

还原原始位置，保留未评分原因。不同标签同一位置可并存；预测不等同于实际发生。

**验收：** 对拍第一个、最后一个与内部位点的窗口；改变 batch size 不应改变坐标或标签顺序。

### 2.8 SignalP 4/5 与 PrediSi PWM

- **实现方式：** 只读工具封装
- **输入：** 已有蛋白序列、工具支持的生物体类别。
- **输出：** 类型、置信度、预测切割边界和版本。

固定 SignalP 主版本与类别选项；v4 的 C/S/Y/D 与 v5 的标签解码不是同一个输出协议。先解析原生字段，再明确「切割后首位」与「最后一个被切残基」的转换。

抽象 PWM 核心：从已对齐的观测统计各列条件概率 p[i,a]，按固定伪计数平滑，与背景 q[a] 形成 log2(p[i,a]/q[a])。对完整观察窗口逐列求和；原版训练矩阵及分数校准不可由公式反推。

**验收：** 用两列非生物符号表对拍对数几率和；用已有工具报告验证无信号时边界为空。该模块用于注释与质控，不给出增强分泌的序列设计。

### 2.9 理论 pI、分子量、消光系数与回归校正

- **实现方式：** 直接实现 + 模型工件
- **输入：** 多链序列、拷贝数、明确的末端/修饰状态、pKa 表。
- **输出：** 理论 pI 向量、质量、消光系数及可选校正 pI。

先确定物种状态模型：每条独立链各有一套自由末端，封端/切除单独表示。需要与历史结果对拍时，另做兼容模式复现原文的拼接与末端预处理；不要把 Q→E 当成焦谷氨酸的精确化学表示。

酸基贡献 -n/(1+10^(pKa-pH))，碱基贡献 +n/(1+10^(pH-pKa))。对总电荷 Q(pH) 在有根区间做二分，Q(mid)>0 时更新低端。端点同号返回未夹根；整个区间不带电则不存在唯一解。

对原文 16 张 pKa 表逐一计算，按模型 manifest 的列顺序拼特征。四回归器 LR、SVR、GBR、Bayesian Ridge 各自预测后等权平均；没有预处理器和权重时只输出理论值。若重新训练，按分子家族分组切分，禁止把相近变体随机泄漏到训练和测试两端。

质量：使用游离残基质量表时，每条链减 (length-1)*水分子质量；使用残基质量表时，每条链末端补一分子水。按实际二硫键数每键约减 2.016 Da（平均质量口径），另外累加明确修饰质量。Pace 摩尔消光系数 5500*W + 1490*Y + 125*二硫键数；除以分子量得质量消光系数。不知道二硫键数时不要把所有 Cys 默认配对当实测事实。

**验收：** 仅有一个 pKa=4 的酸基和一个 pKa=8 的碱基，根为 6；1W+1Y+0 二硫键，摩尔消光系数 6990。四回归预测 [8.32,8.38,8.29,8.35] 的平均值为 8.335，显示舍入单独测试。

### 2.10 有界计量组合枚举

- **实现方式：** 直接实现
- **输入：** 稳定排序的链 ID、目标拷贝向量 t、每维上界、候选预算。
- **输出：** 非零计量向量及目标标记，可附加理化属性。

用计量元组作主键，不要把多位数链索引拼成字符串。源码对拍：

- `funcs/by_product/byproduct.py::generate_by_product`：普通分支按 HC/LC 各自总目标拷贝数为组内各链设上界，其他链用 `max(2, t_i)`。
- `byproduct_v2.py::generate_by_enum`：普通分支才逐链用 `max(2, t_i)`，并可合并结构分支。

两版 IgA/IgM 分支都会收缩对应高拷贝值，其余值原样保留。移植时必须显式选择模式。

估计规模 `∏(cap_i+1)-1`；目标超界再加一条。超过预算时拒绝或显式切换受限模式，禁止静默截断。

核心枚举：`for c in product(range(cap_i+1) for each i): if any(c): emit(c, c==t)`；若 `t` 为正且超界，额外 `emit(t, true)`。启用结构分支时，先按同一链 ID 顺序归一化再取并集。

性质联算独立于枚举：可加性质预计算单链值后做向量点乘；pI 须先累加电荷曲线再求根，不能平均各链 pI。

**验收：** 上界 (2,2) 得 8 条；目标 (4,4,1)、上界 (2,2,1) 得 17 条非空组合和 1 条补入的目标。候选不是形成概率或实测峰归属。

### 2.11 CAI / CPAI / tAI：已有统计表的指标聚合

- **实现方式：** 只读 / 抽象实现
- **输入：** 已确定的逐项权重、相邻项权重、版本和有效项掩码。
- **输出：** 各指标分值及有效计数。

统一对正权重做对数聚合：score = exp(sum(log(w_i))/n)；已有项目定义若对相邻项另有归一化，按定义保留，别用同一个公式假装兼容 CPAI。tAI 的权重来源也不能用 CAI 权重替代。

分开处理未知、真正为零与被排除项，固定平滑和缺失策略。空集合不返回 1。不提供宿主适配序列生成、权重搜索或表达优化流程。

**验收：** 抽象权重 [1.0,0.25] 得 0.5；缺失或零权重须按显式策略处理。CPAI 的项目归一化细节仍待确认。

### 2.12 RNA 最小自由能折叠

- **实现方式：** 只读工具封装
- **输入：** 固定的已存在 RNA 参照、版本和模型参数。
- **输出：** dot-bracket 结构、MFE（kcal/mol）和求解器配置。

仅对既定输入做结构分析。锁定 ViennaRNA 或 LinearFold 版本、温度和参数集；精确热力学 DP 与束近似不承诺逐项一致。

工具内部将区间分解为配对、非配对和多分支等子问题，按热力学能量求最小值并回溯，而非单纯最大化配对数。短序列结构可能有等能解。

**验收：** 结构长度应与输入一致，括号平衡；能量对拍固定工具与参数，不用不同求解器间的绝对一致性作为验收。不把结果反馈至序列设计搜索。

### 2.13 束搜索与模板锁定

- **实现方式：** 抽象实现
- **输入：** 非生物符号序列的每步可选项、锁定槽、状态打分器、束宽 B。
- **输出：** 若干满足约束的高分对象。

从空状态开始，每步展开当前束内所有可行后继；锁定槽只允许等于固定符号。违反硬约束的状态立即丢弃。

合并等价状态前确认其未来可行域和增量分数相同；按 (-score, stable_key) 排序、保留前 B。若束为空则返回无解；这不等于穷举证明无解。

**验收：** 用穷举对拍小输入。例如选项 `[{A,B},{X},{C,D}]`，锁定中间为 `X`，无其他约束时应有 4 个解；小束宽可能丢弃后续最优解。不提供将此搜索连接到密码子、表达、合成冲突的实现。

### 2.14 核酸复杂度、退火温度与引物/同源臂

- **实现方式：** 只读 / 抽象实现
- **输入：** 既有 QC 指标或抽象符号串。
- **输出：** 复杂度与温度报告的统一字段，不输出构建用序列。

抽象复杂度可实现滑窗计数、最大同符号连续段、子串出现次数和固定窗口熵 -sum(p*log2(p))；明确是否计重叠及模糊符号的分母规则。

最近邻 Tm 作为已有报告字段导入，保留温标、参数集、浓度/盐条件及其单位，不把不同条件下数值直接比较。若原报告未记录参数集，则标为不可对拍。

**验收：** XXYY 的二元符号熵为 1 bit；XXXX 为 0 bit、最长同符号段为 4；XXX 内 XX 按重叠计为 2。不提供引物/同源臂生成、组装位点选择或合成筛查规避。

### 2.15 DeepSCM / DeepSP 与黏度回归

- **实现方式：** 工具封装
- **输入：** 既有抗体的公开/许可模型描述符、结构描述符和序列统计。
- **输出：** 物性特征、预测黏度及单位。

先固定描述符 schema：链顺序、IMGT 槽位、gap 索引与 21 通道字典。原文 `272×21` 是该工件约定，不是任意 IMGT 实现对齐后的天然输出。

复用经许可的 DeepSCM / DeepSP 推理工件。原文分别为 1 维与 30 维；后者为 3 类性质 × 10 区域，列顺序以工件为准。结构描述符见 2.16。

按两个随机森林的 manifest 取列、转换并推理。若某路输出的是对数黏度，须先按训练变换逆变换到同一物理单位，再取均值；列映射与聚合口径仍待核实。分位数基于固定训练参考集，不在当前查询批次上重算。

**验收：** 用数值特征夹具检查列错位、缺失及逆变换；同一样本单条与批量推理应一致。没有权重和列映射时只验收适配层，不声明等价复现。

### 2.16 FreeSASA 与 PROPKA

- **实现方式：** 工具封装
- **输入：** 已存在的三维坐标，显式链、模型、构象选择。
- **输出：** 原子/残基 SASA 与残基结构 pKa。

先统一结构解析：选择 model 和 altloc，保留 (chain,resSeq,insertion_code)；多模型、缺失原子、非标准残基不要静默混合。

FreeSASA 固定算法、探针半径和半径分类器，按原子求面积后聚合残基、链，总面积单位 Å²。若需要相对 SASA，再除以定义明确的参考最大面积。

PROPKA 固定版本及输入结构，解析可电离基团的 pKa 和状态。它是结构环境下的经验估计，不等同于整体 pI。按结构键做左连接，不能按工具输出行号拼接。

**验收：** 检查 SASA 非负、原子总和与残基总和一致；验证重名残基在不同链中互不覆盖。缺失残基不可记为零暴露。

### 2.17 IgFold 与 DeepAb

- **实现方式：** 工具封装（既有治疗性抗体评估）
- **输入：** 固定的已存在抗体重/轻链参照及模型工件。
- **输出：** 结构文件、序列到残基的映射和工具置信信息。

不从论文网络结构重建模型。IgFold 从表示生成坐标并可精修；DeepAb 用预测几何约束驱动结构求解。两个适配器分别固定模型、工具版本和精修设置。

输出统一用结构文件加元数据，核对链 ID、顺序、序列覆盖及残基编号。不同工具的原始置信度没有统一物理标尺；不要把任意 PDB B-factor 列解释为同一种置信指标。

**验收：** 用已知非敏感结构夹具验证链对应、缺失残基、编号插入和解析失败。结构只用于已有分子评估，不作为生成或优化生物功能的闭环。

### 2.18 条码拆分、最小化子比对与 Medaka 共识

- **实现方式：** 工具封装（既有测序质控）
- **输入：** 已有安全测序数据、条码清单和参照。
- **输出：** 每样本读数、比对指标、覆盖和共识序列。

用测序平台支持的 demultiplexer 拆分，保留未分类读段；条码模型和 basecaller 版本纳入元数据。

长读段比对用 minimap2：索引稀疏 minimizer，用匹配种子链接候选区间，再在候选处精修。输出用于共识的排序索引比对文件；主/次/补充比对单独统计。

将分样读段与参照交给版本适配的 Medaka 模型，按实际工具接口提交已计算比对或由工具完成比对。共识和低覆盖警告一起输出，避免把共识当成样本不存在低频变异的证据。

**验收：** 检查「输入 = 已分类 + 未分类 + 显式丢弃」的计数守恒。空样本、低覆盖和无法匹配的模型必须给出不同状态。

### 2.19 变异分析与单倍型重建

- **实现方式：** 工具封装 + 可独立统计
- **输入：** 已有样本比对、固定参照与事件过滤策略。
- **输出：** 深度、支持读数、VAF、局部分相及置信标志。

对参照位置生成 pileup。按已固定的质量、比对类型和读段去重规则，计算 VAF = 支持该事件的有效读数 / 该事件有效深度；替换、插缺、断点分开建模，事件归一化后再计数。

简易局部分相：以确实覆盖一组事件的同一读段/分子构建等位向量，将完整向量分组计数。不覆盖的位置标 unknown 而不是参考等位。没有跨位点证据不拼全长。原文确认 sva2.MappingPipeline 接口，不确认重装配内部算法；移植优先封装批准工件，不把简易实现冒充原模块。

环形坐标数据按参照长度归一化，对首尾重复比对按分子与事件去重；阈值只是报告规则，不是跨平台检测限。

**验收：** 单个位点 3/100 得 0.03。两位点边缘频率相同但共现矩阵不同的两套样本，应得到不同局部分相；无桥接覆盖明确为未分相。

### 2.20 CRISPR 在靶/脱靶报告

- **实现方式：** 只读接口
- **输入：** 既有审查通过的结果文件。
- **输出：** 原始指标、参考基因组版本、工具/评分版本和缺失状态的统一表示。

只解析、验证已存报告中的在靶分、脱靶分、错配与 bulge 计数字段；不同工具或数据库版本不强行比较。

区分 0 个报告命中、没有执行扫描、扫描失败三种状态。保留原始排序值及方向，不自行添加工程候选排序规则。

**验收：** 用纯数值夹具验证空值、零值、重复记录和版本不匹配。原文未确认底层模型，不提供向导设计、候选枚举或编辑优化流程。

### 2.21 基因组区间提取与剪接重建

- **实现方式：** 工具封装
- **输入：** 同一版本的既有参考 FASTA 与 BED/GFF3。
- **输出：** 区间或转录本结果及坐标映射。

确认 contig 名匹配和区间合法；GFF3 [s,e] 转 BED [s-1,e)。单区间用 bedtools getfasta，带方向时保留 strand。

转录本交由 gffread 等工具从父子关系提取；手工对拍时按转录方向连接外显子，负链需正确反向互补。外显子结果与 CDS 结果分开；CDS 的 phase 用于读框解释，不能简单地对每个片段都删除 phase 个碱基再拼接。

**验收：** GFF 1..3 转 [0,3) 应提取 3 个字符；用两外显子负链夹具验证拼接顺序，并检查同基因多转录本不会互相覆盖。

### 2.22 分域加权结构相似度

- **实现方式：** 直接实现
- **输入：** 已有分子分桶特征集合，桶键 fc,h,v,p,u。
- **输出：** 逐分子原始分、查询自匹配分及可选归一化分。

检索端只依赖同版本的二值特征。对每桶令 A=查询特征集合、B=候选集合，得到 n11=|A∩B|、n10=|A-B|、n01=|B-A|。共同缺失权重为零，无需构造全局全集。

非 u 桶得分 positive[k]*n11 - 5*(n10+n01)，正权重为 fc=20,h=15,v=10,p=10；u 全部为零。全桶相加后按 (score 降序, molecule_id 升序) 排序。

自匹配分用 score(query,query) 计算。归一化可取 score/score_same，自匹配分为零时返回空；负分可保留。分数不能证明图同构，特别是桶内二值化已经丢失拓扑和重复次数。

**验收：** 查询 fc={A},v={X}，候选 fc={A},v={Y}，得 20-5-5=10，自匹配是 30。全为 u 时归一化为空。上游 vid 的类型/聚类语义不是这个评分器的职责。

## 3. 移植交付清单

按「最小核 → 工具 adapter → 有工件才接模型」推进，避免一上来追求全链路复现。

1. **最小核：** 先实现 2.1、2.9 物理公式、2.10 枚举、2.22 评分；用本手册小样例固定基础行为。
2. **外部工具：** 每个工具一个 adapter；固定版本、输入规范、输出头、超时与错误分类。先用保存的工具报告验证解析，再跑真实工具。
3. **模型工件：** 每个模型交付权重 / 校验和、输入 schema 与列序、预处理与目标单位、固定参考输入输出。缺任一项则标为「替代实现」或「未复现」。
4. **验收记录：** 每条案例保留输入、配置、预期、实际、误差容限与数据来源。研究文档中的「合理推断」「待确认」写入兼容性清单，不写成默认参数。

## 4. 逐算法伪代码（对应 2.1–2.22）

约定：`CALL` 表示调用已有工具或模型，不代表仓库内实现了其内部算法；`PARSE` 表示按所选版本解析输出。路径以对应项目目录为根。「移植版」片段有意将异常处理、确定性排序等与历史行为分离。涉及生物序列工程与候选设计的条目，只给出只读处理或抽象算法。

### 4.1 成对序列比对

**源码定位：** `bioapp-molecule-main/funcs/sequence_section/draw_struct.py` 有 pairwise2.align.localxx 调用（匹配 1、错配和缺口 0）；下方是可移植的通用实现，不把该参数推及 SVA。

```text
ALIGN(A, B, mode, scoring):
    if mode == GLOBAL_LINEAR:
        初始化 D 首行和首列为累计缺口罚分
        对每个内部格取 max(左上 + 替换分, 上 - gap, 左 - gap)
        从 D[末行,末列] 回溯至原点
    else:
        全局按 2.1 初始化 M, X, Y 的边界；局部边界分置零
        初始化回溯表，局部边界标为停止点
        按行遍历每个内部格:
            按 2.1 的三态递推求 M, X, Y，记录每态的前驱
            若是局部比对，将非正分状态置零并标为停止点
        全局取末格最佳状态；局部取全表最佳状态
        按前驱回溯：M 消耗双方；X 仅消耗 A；Y 仅消耗 B
    return 分数、对齐串、A 和 B 的半开区间
```

### 4.2 BLASTP 局部搜索

**源码定位：** `bioapp-molecule-main/funcs/sequence_section/sequence_section.py::blastp` 使用 BLASTP XML；筛选和排序是可配置的移植层。

```text
SEARCH(query, protein_db, policy):
    report = CALL blastp(query, protein_db, format=XML)
    hits = []
    for (subject, hsp) in PARSE(report):
        if hsp.aligned_length == 0: continue
        identity = hsp.identities / hsp.aligned_length
        qrange = convert_closed_to_half_open(hsp.query_start, hsp.query_end)
        subject_range = convert_closed_to_half_open(hsp.subject_start, hsp.subject_end)
        if passes(identity, hsp.aligned_length, hsp.evalue, policy):
            hits.add(subject.id, qrange, subject_range, identity, hsp.bitscore)
    return stable_top_k(hits, policy)
```

### 4.3 Profile HMM 与抗体编号

**源码定位：** `bioapp-molecule-main/funcs/sequence_section/sequence_section.py` 分别调用 ANARCI、框架区 HMM 库和恒定区 HMM 库。

```text
ANNOTATE(fasta, scheme, fr_db, fc_db):
    numbering = PARSE(CALL ANARCI(fasta, scheme, germline_if_enabled))
    fr_hits = PARSE(CALL hmmscan(fasta, fr_db, fr_threshold))
    fc_hits = PARSE(CALL hmmscan(fasta, fc_db, fc_threshold))
    for domain in numbering:
        映射标准编号与插入码到原序列位置；保留 gap，不为 gap 分配原索引
        按 scheme 的区域定义标注 FR/CDR
    return numbering, fr_hits, fc_hits
```

### 4.4 OAS 位置频率与 OASis

**源码定位：** `bioapp-sequence-liability/functions/main/humanization.py::PeptideHumanness`；计数缺失规则按 2.4 的移植契约处理。

```text
MEASURE(seq, numbered, counts, peptide_index, cutoff):
    for (position, residue) in numbered:
        freq[position] = safe_div(counts[position,residue], total_at(position))
    for start in range(max(0, length(seq)-8)):
        peptide = seq[start:start+9]
        prevalence[start] = lookup_subject_prevalence(peptide_index, peptide)
    known = remove_unknown(prevalence.values)
    return freq, prevalence, safe_div(count(value >= cutoff in known), size(known))
```

### 4.5 Sapiens 模型分数（只读）

**源码定位：** `bioapp-sequence-liability/functions/main/humanization.py`；适配保存的报告，不重现迭代替换。

```text
READ_ORIGINAL_SCORES(reference, report):
    检查模型版本、输出分数类型、token 至原序列位置的映射
    for row in report:
        if row 是特殊 token 或 padding: continue
        position = original_index(row)
        emit position, score_of(row, reference[position]), report.score_type
```

### 4.6 netMHCIIpan 结果解析（只读）

**源码定位：** `bioapp-sequence-liability/functions/main/netMHC.py`。

```text
PARSE_MHC_REPORT(report, rank_column, strong, weak):
    确认 rank_column 是 EL 或 BA 百分位秩列
    for row in report:
        x = parse_optional_number(row[rank_column])
        tier = UNKNOWN if x is missing else STRONG if x <= strong
               else WEAK if x <= weak else BELOW_REPORTING_THRESHOLD
        emit row.sequence_id, row.coordinates, row.allele, row.core, x, tier
```

### 4.7 MultiCNN / CapsNet PTM 预测

**源码定位：** `bioapp-sequence-liability/functions/main/ptm/predict_multi_batch.py::batch_predict`。

```text
PREDICT_PTM(sequence, manifest):
    for label in manifest.task_order:
        sites = 原序列中与该任务支持残基类型匹配的位置
        windows = fixed_width_windows(sequence, sites, manifest.width, manifest.padding)
        scores = CALL trained_predictor(label, encode(windows, manifest.vocabulary))
        按 sites 恢复输出顺序，保留该 label 的分数与阈值
    return 按原始位置和修饰标签索引的结果
```

### 4.8 SignalP 与 PWM

**源码定位：** `bioapp-molecule-main/funcs/signal_peptide_predict/` 有 v4/v5 适配代码。PWM 只给出通用符号窗口打分，不等同于 PrediSi 的训练矩阵。

```text
READ_SIGNAL_ANNOTATION(report, version):
    result = version_specific_parser(report, version)
    return result.type, result.score, normalized_boundary_or_null(result)

PWM_SCORE(observed_symbols, log_odds):
    assert width(observed_symbols) == width(log_odds)
    return sum(log_odds[i, symbol] for i, symbol in enumerate(observed_symbols))
```

### 4.9 pI、质量和消光系数

**源码定位：** `bioapp-molecule-main/funcs/main_pi/pi.py::calc_pi_method` 确认了历史特征顺序与四路平均；`funcs/by_product/product_info.py` 是相关性质计算入口之一。

```text
ESTIMATE_PI(chains, mode, ordered_pka_tables, four_models?):
    groups = count_ionizable_groups(chains, mode)
    # 兼容模式复用历史预处理及拼接规则；物理模式按各链自由末端计数
    features = []
    for table in ordered_pka_tables:
        Q = lambda pH: positive_charge(groups, table, pH) - negative_magnitude(groups, table, pH)
        features.add(bisect_zero_if_bracketed(Q))
    return features, mean(predict(model, features) for model in four_models)
                     if 全部特征可用且工件齐全 else null

ESTIMATE_MW_EC(chains, ss_bonds, declared_modifications, residue_mass):
    mass = sum(chain.copies * (sum(residue_mass[r] for r in chain.seq) + WATER)
               for chain in chains)
    mass = mass - ss_bonds * TWO_HYDROGEN_MASS + sum(declared_modifications.mass_delta)
    ec = 5500 * total_weighted_count(chains, W) + 1490 * total_weighted_count(chains, Y)
         + 125 * ss_bonds
    return mass, ec, safe_div(ec, mass)
```

质量示例使用已脱水的残基质量表；未知二硫键数时不默认全配对。历史性质兼容需另按对应入口的修饰和质量常数对拍。

### 4.10 有界副产物计量枚举

**源码定位：** `bioapp-molecule-main/funcs/by_product/byproduct.py` 与 byproduct_v2.py；保留两套普通分支上界。

```text
ENUM_BYPRODUCT(chains, targets, mode, ig_type, budget):
    if ig_type in {IgA, IgM}:
        high = 4 if ig_type == IgA else 10
        caps = [2 if t == high else t for t in targets]
    else if mode == LEGACY:
        hc_total, lc_total = total_target_copies_by_HC_and_LC(chains, targets)
        caps = [hc_total if chain 是 HC else lc_total if chain 是 LC
                else max(2, t) for chain,t in zip(chains, targets)]
    else:
        caps = [max(2, t) for t in targets]
    outside = any(t > cap for t,cap in zip(targets,caps))
    require product(cap+1 for cap in caps) - 1 + outside <= budget
    for counts in cartesian_product_of_ranges(caps):
        if any(counts): emit counts, counts == targets
    if outside: emit targets, true
```

V2 若同时启用结构分支，用计量元组去重后补齐目标，不把两条路径得到的同一组合计作两个产物。

### 4.11 CAI / CPAI / tAI（只读聚合）

**源码定位：** `bioapp-codon-pipe/funcs/codon_select.py` 有 CAI 计算入口。下方仅聚合已给定的权重，不生成候选序列；项目 CPAI 公式仍需核实。

```text
AGGREGATE(weights, policy):
    values = apply_explicit_missing_and_zero_policy(weights, policy)
    if values 为空: return null, 0
    if 允许保留零且存在零: return 0, size(values)
    require all(value > 0 for value in values)
    return exp(mean(log(value) for value in values)), size(values)
```

### 4.12 RNA MFE 折叠（只读）

```text
FOLD_EXISTING_REFERENCE(reference, solver_config):
    report = CALL pinned_folding_tool(reference, solver_config)
    structure, energy = PARSE(report)
    require length(structure) == length(reference)
    require is_balanced_dot_bracket(structure, solver_config.notation)
    return structure, energy, "kcal/mol", solver_config.version
```

此处为 ViennaRNA/LinearFold 工具接口，不假定两者给出相同能量或结构，也不连接到候选优化。

### 4.13 束搜索与锁定槽（非生物符号）

```text
BEAM(slots, locked, B):
    states = [empty]
    for i, choices in enumerate(slots):
        next_states = []
        for state in states:
            for value in choices:
                if i in locked and value != locked[i]: continue
                child = append(state, value)
                if abstract_constraints_pass(child): next_states.add(child)
        states = first_B(sort(next_states, key=[REDACTED: Secret] stable_key)), B)
        if states is empty: break
    return states
```

### 4.14 复杂度 / Tm（抽象统计与报告导入）

```text
SYMBOL_COMPLEXITY(symbols, window_size):
    for window in complete_windows(symbols, window_size):
        counts = histogram(window)
        p = counts.values / length(window)
        emit window.start, -sum(x * log2(x) for x in p if x > 0), longest_run(window)

IMPORT_TM(report):
    return parsed_temperature, temperature_unit, parameter_set, condition_metadata
```

不实现引物、同源臂、合成片段选择或筛查规避。

### 4.15 DeepSCM / DeepSP 与黏度模型

**源码定位：** `bioapp-cldvisdpd/funcs/viscosity_predictor.py::predict_viscosity`。这份源码的具体聚合是两路都取指数后平均，不是先平均对数。

```text
VISCOSITY(existing_records):
    inputs = prepare_existing_sequences_and_structures(existing_records)
    feature_rows = CALL existing_feature_pipeline(inputs)
    log_y1 = CALL model_logy(select_columns(feature_rows, MODEL_LOGY_COLUMNS))
    log_y2 = CALL model_all(select_columns(feature_rows, MODEL_ALL_COLUMNS))
    y = (exp(log_y1) + exp(log_y2)) / 2
    return properties_from(feature_rows), round_each(y, 4)
```

DeepSCM/DeepSP 的槽位、通道和描述符顺序由各自模型工件定义。移植其他版本时不要自动套用两路 exp。

### 4.16 FreeSASA 与 PROPKA

**源码定位：** `bioapp-cldvisdpd/funcs/PCproperties.py` 的相关 FreeSASA 调用显式选用 ShrakeRupley，结构 pKa 通过 propka3。

```text
STRUCTURAL_PROPERTIES(pdb):
    structure = normalize_model_altloc_and_residue_keys(pdb)
    atom_area = CALL FreeSASA(structure, algorithm=ShrakeRupley, pinned_parameters)
    residue_area = sum_by_residue_key(atom_area)
    structure_pka = PARSE(CALL propka3(structure))
    return left_join_by_residue_key(residue_area, structure_pka)
```

### 4.17 IgFold / DeepAb（既有治疗性抗体评估）

**源码定位：** `kang_chen__AB_fold/funcs/run_abfold.py`；以下为工具适配层，不复写模型。

```text
FOLD_EXISTING_ANTIBODY(heavy, light, engine, config):
    engine_impl = select_configured_adapter(engine)
    structure, tool_metrics = CALL engine_impl({H:heavy, L:light}, config)
    residue_mapping = map_output_chains_to_input(structure, heavy, light)
    return structure, residue_mapping, tool_metrics, engine_impl.version
```

### 4.18 条码拆分、比对与 Medaka

**源码定位：** `kang_chen__Biosuite_Nanopore_analysis/sbc_ngs/pathway.py` 含 Medaka 调用；下方为质控工作流，独立 QC 比对不一定作为该 Medaka CLI 的输入。

```text
SEQUENCING_QC(existing_reads, sample_sheet, existing_reference, config):
    samples, unassigned = CALL demultiplexer(existing_reads, sample_sheet)
    for sample in samples:
        if sample.reads is empty: emit NO_READS; continue
        alignments = CALL configured_long_read_aligner(sample.reads, existing_reference)
        qc = summarize_coverage_and_alignment_classes(alignments)
        consensus = CALL pinned_medaka(sample.reads, existing_reference, config.model)
        emit sample.id, qc, consensus, low_coverage_flags(qc)
    return results, count(unassigned)
```

### 4.19 SVA 与单倍型质控

**源码定位：** `kang_chen__Biosuite_sva/funcs/run_sva.py` 从 sva2 导入 MappingPipeline。以下是对已有比对数据的简化统计，不是该依赖内部的组装算法。

```text
SUMMARIZE_EXISTING_ALIGNMENTS(alignments, reported_events, reported_event_blocks, policy):
    molecules = filter_and_deduplicate(alignments, policy)
    for event in reported_events:
        covering = molecules_with_informative_coverage(molecules, event)
        support = count_supporting(covering, event)
        emit event, support, size(covering), safe_div(support, size(covering))
    for block in reported_event_blocks:
        fully_observed = allele_vectors_with_no_unknown(molecules, block)
        emit block, histogram(fully_observed) if nonempty else UNPHASED
```

其中 VAF_or_null = safe_div(count_supporting, size(covering))，不把未覆盖视为参考等位。

### 4.20 CRISPR 报告规范化（只读）

```text
NORMALIZE_EXISTING_REPORT(report):
    verify_schema_and_reference_version(report)
    for row in report:
        status = FAILED if row.scan_failed else NOT_RUN if not row.scan_executed else DONE
        emit row.id, status, original_scores(row), optional_original_counts(row), versions(row)
```

不提供向导设计、候选枚举或编辑优化；项目底层评分模型也未确认。

### 4.21 区间提取和剪接重建

**源码定位：** `kang_chen__biosuite_geneinfo/funcs/geneinfo.py` 调用 gffread 生成转录本、CDS 和蛋白文件。

```text
EXTRACT(reference, annotations, intervals):
    validate_contigs_and_bounds(reference, annotations, intervals)
    bed = convert_intervals_to_half_open_if_needed(intervals)
    segments = CALL bedtools_getfasta(reference, bed, strand_mode)
    transcripts, cds, proteins = CALL gffread(annotations, reference)
    return segments, index_by_transcript_id(transcripts, cds, proteins)
```

### 4.22 分域加权结构相似度

**源码定位：** `xiao_cong__molecule_search/funcs/molecule_nebula.py::compare_pattern` 和 cal_similarity_score。源码在对齐的二值表上统计四格，对每桶缺失或新增特征，移植时应先做 schema 对齐，而不是默默填零。

```text
SCORE(A, B):
    assert same_bucket_and_feature_schema(A, B)
    weights = {v:[10,-5,-5,0], fc:[20,-5,-5,0], h:[15,-5,-5,0],
               p:[10,-5,-5,0], u:[0,0,0,0]}
    score = 0
    for bucket in weights:
        counts = [0,0,0,0]
        for key in A[bucket]:
            cell = INDEX_OF((A[bucket][key], B[bucket][key]), [(1,1),(1,0),(0,1),(0,0)])
            counts[cell] += 1
        score += dot(weights[bucket], counts)
    return score

RANK(query, library):
    rows = [(id, SCORE(query, features)) for id, features in library]
    return stable_sort_by_score_descending(rows), SCORE(query, query)
```

## 5. 实现类型速查

| 算法 | 实现方式 | 要点 | 伪代码 |
| --- | --- | --- | --- |
| [2.1 NW/Gotoh/SW 比对](#21-成对序列比对NeedlemanWunsch--Gotoh--SmithWaterman) | 直接实现 | 三态仿射缺口；小样例固定分数 | [4.1](#41-成对序列比对) |
| [2.2 BLASTP](#22-BLASTP-局部相似性搜索) | 工具封装 | 固定库/矩阵；解析 HSP；业务 Top K 与工具截断分开 | [4.2](#42-BLASTP-局部搜索) |
| [2.3 HMM/ANARCI](#23-Profile-HMM-与抗体编号) | 工具封装 | 编号与插入码单独存；FR/CDR 按 scheme 表 | [4.3](#43-Profile-HMM-与抗体编号) |
| [2.4 OAS/OASis](#24-OAS-位置频率与-OASis-九肽) | 直接实现（只读） | 频率 + 九肽流行度；Identity 分母规则明确 | [4.4](#44-OAS-位置频率与-OASis) |
| [2.5 Sapiens](#25-Sapiens--RoBERTa-掩码语言模型) | 只读 | 只读原残基模型分，不产出替换序列 | [4.5](#45-Sapiens-模型分数只读) |
| [2.6 netMHCIIpan](#26-netMHCIIpan-肽MHC-II-预测结果解析) | 只读解析 | EL/BA 分列；%Rank≠免疫概率 | [4.6](#46-netMHCIIpan-结果解析只读) |
| [2.7 PTM](#27-翻译后修饰预测MusiteDeep-路线) | 工具封装 | 33 窗、多标签并存；坐标与 batch 无关 | [4.7](#47-MultiCNN--CapsNet-PTM-预测) |
| [2.8 SignalP/PWM](#28-SignalP-45-与-PrediSi-PWM) | 只读 | v4/v5 协议不同；PWM 抽象打分 ≠ PrediSi 原矩阵 | [4.8](#48-SignalP-与-PWM) |
| [2.9 pI/MW/ε](#29-理论-pI分子量消光系数与回归校正) | 直接实现+工件 | 二分求根；16 表特征；四模型等权；Pace 公式 | [4.9](#49-pI质量和消光系数) |
| [2.10 副产物枚举](#210-有界计量组合枚举) | 直接实现 | 两套上界模式（legacy vs v2）；超预算拒绝 | [4.10](#410-有界副产物计量枚举) |
| [2.11 CAI/CPAI/tAI](#211-CAI--CPAI--tAI已有统计表的指标聚合) | 只读/抽象 | 对数几何平均；不生成序列 | [4.11](#411-CAI--CPAI--tAI只读聚合) |
| [2.12 RNA MFE](#212-RNA-最小自由能折叠) | 只读工具 | 锁版本；不反馈设计搜索 | [4.12](#412-RNA-MFE-折叠只读) |
| [2.13 束搜索](#213-束搜索与模板锁定) | 抽象（非生物） | 锁定槽 + Top-B；不接密码子优化 | [4.13](#413-束搜索与锁定槽非生物符号) |
| [2.14 复杂度/Tm](#214-核酸复杂度退火温度与引物同源臂) | 只读/抽象 | 熵/同聚物；Tm 只导入报告字段 | [4.14](#414-复杂度--Tm抽象统计与报告导入) |
| [2.15 DeepSP/黏度](#215-DeepSCM--DeepSP-与黏度回归) | 工具封装 | 固定特征字段及列序；源码中两路预测分别取指数后再平均 | [4.15](#415-DeepSCM--DeepSP-与黏度模型) |
| [2.16 FreeSASA/PROPKA](#216-FreeSASA-与-PROPKA) | 工具封装 | 按残基键左连接；缺失≠零暴露 | [4.16](#416-FreeSASA-与-PROPKA) |
| [2.17 IgFold/DeepAb](#217-IgFold-与-DeepAb) | 工具封装 | 适配器；只评估已有分子 | [4.17](#417-IgFold--DeepAb既有治疗性抗体评估) |
| [2.18 Nanopore/Medaka](#218-条码拆分最小化子比对与-Medaka-共识) | 工具封装 | 计数守恒；低覆盖单独状态 | [4.18](#418-条码拆分比对与-Medaka) |
| [2.19 SVA](#219-变异分析与单倍型重建) | 封装+独立统计 | VAF；简易分相≠原 sva2 内部算法 | [4.19](#419-SVA-与单倍型质控) |
| [2.20 CRISPR](#220-CRISPR-在靶脱靶报告) | 只读 | 区分 0 命中 / 未跑 / 失败 | [4.20](#420-CRISPR-报告规范化只读) |
| [2.21 geneinfo](#221-基因组区间提取与剪接重建) | 工具封装 | GFF↔BED；gffread 重建转录本 | [4.21](#421-区间提取和剪接重建) |
| [2.22 分子图相似度](#222-分域加权结构相似度) | 直接实现 | fc/h/v/p 加权；u=0；稳定排序 | [4.22](#422-分域加权结构相似度) |


## 6. 后续方向

| 方向 | 对实现侧的含义 |
| --- | --- |
| 配对链 + 结构感知多模态 | 人源化 / 结构评估接口需预留「重轻链联合输入」与复合物结构字段，避免继续写成单链独立评分 |
| 多目标帕累托联合优化 | 各风险预测器应能被同一调度层调用，并返回可比较的目标向量，而不是只出独立 PDF 报表 |
| 制剂条件感知黏度 | 黏度模型输入需显式携带缓冲液 pH、离子强度与辅料条件；缺条件时不得静默套用训练缓冲液 |
| LinearDesign / 翻译动力学 | 密码子模块在保留 CAI/MFE 约束的同时，应能切换到可审计的联合优化或滴度监督模型 |
| 碱基编辑 / 先导编辑 | CRISPR 报告规范化需扩展编辑器类型、旁观者突变与 pegRNA 字段，而不是只服务经典 Cas 切割 |
| 测序与工艺检索智能化 | 放行链路可接入更高精度化学与甲基化信号；分子检索可叠加拓扑同构、结构嵌入与历史工艺成功率 |

更完整的「现状 / 趋势」对照见研究文档 [§8 Technology Trends](./insilico.md#8-technology-trends)。
