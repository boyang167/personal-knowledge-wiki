---
title: "抗体从头理性设计：开源工具与端到端流程"
description: "按表位定义、框架选择、CDR 骨架、序列生成、结构预测、对接、亲和力打分、可开发性和定稿，整理 2024–2025 年可本地部署的开源工具与三条一体化 pipeline。"
category: 生物制药
date: 2026-11-24
readTime: 18 分钟
icon: 🧬
featured: false
draft: false
---

> **系列笔记**：[分类术语](./Antibody_design_basics.md) · [Y 形结构与 V(D)J](./Antibody_design_basics2.md) · [序列注释与 Fc 工程](./AntibodyKnowledge1.md) · [算法总览](./Antibody_algorithm_overview.md)

从头理性设计（de novo rational antibody design）是在已知或假定的抗原和表位约束下，用计算生成、过滤并迭代 VH/VL 或 VHH，得到可表达、能结合、值得送去实验的候选。它和两件事并列：在已有 binder 上做亲和力成熟，以及用杂交瘤或展示文库从实验里筛。分子格式和 CDR 的含义见 [结构篇](./Antibody_design_basics2.md)。

下文说的「开源」指代码或权重能从公开仓库拿到。PyRosetta、AlphaFold3 权重和 FoldX 用得很广，但学术许可、商业许可以及权重申请是另一套规则，表里单独标出。许可会改，落地前以各仓库当时的条款为准。

---

## 1. 端到端流程

实际运行不是一条直线。序列生成、结构预测和打分之间会来回多轮。先看整条闭环，再按步骤 0 到 8 选工具。

![抗体从头理性设计端到端流程总览](../img/bioinformatics/antibody-denovo-pipeline-overview-comic.png)

<p align="center"><em>图 1：从表位出发，经过框架、CDR、序列、结构和打分，回到可开发性与合成。图为流程示意。</em></p>

![步骤 0–8 的任务、代表工具和迭代反馈](../img/bioinformatics/antibody-denovo-pipeline-overview.png)

<p align="center"><em>图 2：每一步的输入、代表工具，以及结构或分数不合格时退回哪一层。</em></p>

一体化 pipeline 把其中几步包在一起，见第 11 节和图 3。单步工具仍是要改流程时的积木。

---

## 2. 步骤 0：靶标和表位

这一步固定抗原序列或结构、构象状态（apo 或 holo），以及表位残基或热点。后面的扩散、对接和 CDR 设计都靠这些几何锚点。

| 任务 | 输入 | 输出 | 工具 | 备注 |
|------|------|------|------|------|
| 抗原结构 | 氨基酸序列 | PDB / mmCIF | AlphaFold2、ColabFold、ESMFold、Boltz-1、Boltz-2、Chai-1、Protenix | AF2、Boltz、Chai、Protenix 多为 Apache 或 MIT。AF3 代码公开，权重需申请 |
| 构象集合 | 序列或低分辨结构 | 多构象模型 | AFsample2、AF-cluster、BioEmu，或 ESMFold 后再做 MD | 表位落在柔性环上时要采样，不要只用一个静态模型 |
| 线性或构象表位（序列） | 抗原 FASTA | 残基概率 | [BepiPred 3.0](https://github.com/UberClifford/BepiPred-3.0) | 基于 ESM-2，学术免费 |
| 构象表位（结构） | 抗原 PDB | 表面候选表位 | DiscoTope 3.0、PEPITO、ElliPro | DiscoTope 3 使用蛋白质语言模型；部分是在线服务 |
| 已有复合物的界面 | 抗体–抗原 PDB | 接触残基、埋藏表面积 | FreeSASA、ProDy、PyMOL、biotite | 有共晶时，这是表位注释的对照 |
| 热点约束 | 抗原 PDB + 残基列表 | 给扩散或对接的约束 | PyMOL 或自写脚本 | RFantibody、Germinal、mBER 都接受用户指定的 epitope 残基 |

治疗性靶点优先用实验结构，或 AF3、Boltz 里置信度高的区域。表位预测给出的是候选集合。还要同时排除跨膜区、糖基化掩盖的表面，并写明同源多态、pH 和离子条件是否改变表位。热点指界面上贡献大部分结合自由能的少数残基，用来约束扩散或对接。

---

## 3. 步骤 1：格式和框架

先定分子格式：VHH、scFv、Fab 或双特异性构建。再选框架区模板和 VH–VL 配对策略，让后面设计的 CDR 落在能折叠、能表达的骨架上。

| 任务 | 输入 | 输出 | 工具或数据 | 备注 |
|------|------|------|------------|------|
| 编号和域注释 | VH/VL FASTA | IMGT、Kabat 或 Chothia 边界 | [ANARCI](https://github.com/oxpig/ANARCI)、AbNumber | 工业流程里 ANARCI 很常见 |
| 结构抗体库 | 靶标、家族、物种 | 同源框架、CDR 长度 | [SAbDab](https://opig.stats.ox.ac.uk/webapps/newsabdab/sabdab/)、Thera-SAbDab | 含 PDB、VH–VL 配对和抗原注释 |
| 天然配对序列 | 物种、链型 | 大规模抗体序列 | OAS（Observed Antibody Space） | 用来训练蛋白质语言模型和 humanness 基准 |
| 胚系和 V(D)J | 序列 | 胚系基因、突变位点 | IMGT/V-QUEST、IgBLAST | 免疫原性评估的输入。片段如何落到 CDR，见 [结构篇](./Antibody_design_basics2.md) |
| VH–VL 配对 | 一条 VH 和多条 VL | 配对分数 | ABPair、DeepAb 的配对模块 | 共折叠的 ipTM 也可以当作配对是否成立的检查 |
| 治疗性框架模板 | 格式需求 | 稳定 FR 序列 | Thera-SAbDab 统计、文献模板 | 没有单一官方模板，多从 SAbDab 聚类 |
| VHH 模板 | 序列 | VHH 结构和 CDR3 长度 | SAbDab 的 nanobody 标签、NanoNet | 单域，没有轻链配对 |

从头设计通常固定框架，主要改 CDR，尤其是 CDR-H3。整条可变区都从头生成时，可开发性过滤要更严。VH–VL 配错是 scFv 和 Fab 的常见失败，要显式做配对预测或共折叠。

---

## 4. 步骤 2：结合位点与 CDR 骨架

这一步在表位附近生成抗体主链，决定 CDR 环的形状和朝向。它设计的是结构，序列留到下一步。

| 任务 | 输入 | 输出 | 工具 | 备注 |
|------|------|------|------|------|
| 表位靶向骨架扩散 | 抗原 PDB、hotspot、抗体框架 | 主链或全原子设计 | [RFantibody](https://github.com/RosettaCommons/RFantibody) | 抗体微调的 RFdiffusion，MIT |
| 表位靶向 hallucination | 抗原、表位、格式参数 | 复合物优化轨迹 | [Germinal](https://github.com/SantiagoMille/germinal) | ColabDesign 加 AF-Multimer 梯度；依赖 PyRosetta 学术许可 |
| 模板上的反向传播 | 抗原、binder 模板、hotspot | 优化后的复合物 | [mBER](https://github.com/manifoldbio/mber-open) | ColabDesign 加 AF-Multimer |
| 抗体复合物扩散 | 表位、长度约束 | CDR 构象 | [DiffAb](https://github.com/luost26/diffab) | 扩散模型直接生成 CDR |
| 多条 CDR 一起设计 | 抗原和框架 | CDR 序列与结构 | dyAb、MEAN | 几何网络上的迭代或端到端 CDR 设计 |
| 通用 binder 骨架 | 靶标表面 | 非抗体专用主链 | RFdiffusion、RFdiffusion3、Chroma、Genie 2 | 之后再嫁接到抗体框架，或用来启发纳米抗体 |
| 传统对接 | 抗原和抗体同源模型 | 对接复合物 | HADDOCK3、LightDock、ZDOCK、ClusPro | HADDOCK3 开源，能加表位约束 |
| Rosetta 抗体对接 | 抗原和抗体 | 低能姿态 | SnugDock、RosettaAntibody | 需要 Rosetta 许可 |

RFantibody、Germinal、mBER 是当前三条表位靶向路线：扩散、hallucination、在模板上反传。VHH 没有轻链，管线更短。全长 IgG 还要另做 Fc 和表达格式，那一步超出 CDR 设计。

---

## 5. 步骤 3：序列设计

骨架大致固定之后，给 CDR 或整段可变区填氨基酸，形成候选库。

| 任务 | 输入 | 输出 | 工具 | 备注 |
|------|------|------|------|------|
| 结构条件序列设计 | 主链和固定位点 | 序列 | [ProteinMPNN](https://github.com/dauparas/ProteinMPNN)、LigandMPNN | MIT，通用逆折叠里用得最多 |
| 只设计 CDR | 抗体 PDB 和设计掩码 | CDR 序列 | AbMPNN（Germinal 里）、RFantibody 的 CDR-only MPNN | 框架残基保持不动 |
| 逆折叠加语言模型梯度 | 骨架和目标 | 序列轨迹 | ColabDesign、LM-design | 与 AlphaFold2 的梯度一起用 |
| 抗体序列模型 | 部分序列或掩码 | 全序列、嵌入 | [AbLang](https://github.com/oxpig/AbLang)、AbLang2、AntiBERTy、IgLM | 公开权重 |
| 条件生成 | 物种、CDR 长度、基因等 | 全序列或补全 | [AbBFN2](https://github.com/instadeepai/AbBFN2) | Bayesian Flow Network |
| 通用蛋白质语言模型 | 结构和序列掩码 | 突变建议 | ESM-IF1、ESM-2 | Meta 的 fair-esm |
| 能量加蒙特卡洛 | 结构和突变集 | 低能序列 | Rosetta AntibodyDesign、RAbD | 适合少量精细优化，需要 Rosetta |
| 序列和结构联合扩散 | 复合物框架 | 序列加侧链 | MultiFlow、Chroma 的部分模式 | 研究向，抗体专用例子还少 |

常见组合是：RFdiffusion 或 Germinal 出骨架，ProteinMPNN 或 AbMPNN 出序列，再把结构重新预测一遍做过滤。AbLang、IgLM 也用来给 hallucination 提供梯度，或在序列后处理里去掉罕见 motif。每轮可以先产生几百到上万条序列，再用结构和分数收到几十到一两百条去合成。

---

## 6. 步骤 4：结构与复合物预测

检查这条序列能否折成预期的抗体，并和抗原形成说得通的界面。这是计算机过滤的核心。

| 任务 | 输入 | 输出 | 工具 | 备注 |
|------|------|------|------|------|
| Fv 或 VHH 单体 | VH/VL 或 VHH | PDB | [IgFold](https://github.com/Graylab/IgFold)、ImmuneBuilder（ABodyBuilder2/3） | Oxford OPIG，速度快。纳米抗体用 NanoBodyBuilder |
| 通用复合物 | 多链序列 | 结构，以及 pLDDT、ipTM | AlphaFold2-Multimer、[ColabFold](https://github.com/sokrypton/ColabFold) | 抗体–抗原常用；CDR-H3 的置信度经常偏低 |
| 相互作用共折叠 | 抗体序列加抗原序列 | 复合物 | AlphaFold3、[Boltz-1/2](https://github.com/jwohlwend/boltz)、Chai-1、Protenix | Boltz 的权重更便于本地使用；AF3 权重需申请 |
| 质量指标 | PDB | pLDDT、ipTM、PAE、RMSD | OpenStructure 或自写脚本 | 阈值按项目自己的阳性对照来定 |
| 多种子集合 | 同一条序列 | 构象分布 | AF2 dropout、AFsample、多个随机种子 | 界面柔性大时要做 |

实用的分层是：IgFold 做快速单体预筛，Boltz 或 AF3 做复合物精评。框架区 pLDDT 高、CDR-H3 不要明显崩溃、ipTM 或对接分数能把候选分开。设计序列再预测之后，CDR 的 RMSD 如果和原设计差得很大，就丢掉。

---

## 7. 步骤 5：对接和界面精修

在预测复合物上修 CDR 与抗原的几何：氢键、盐桥、冲突和堆积。

| 任务 | 输入 | 输出 | 工具 | 备注 |
|------|------|------|------|------|
| 带约束的柔性对接 | 抗原、抗体、约束 | 对接集合 | [HADDOCK3](https://github.com/haddocking/haddock3) | GPL，支持表位和 AIR 约束 |
| 轻量蛋白对接 | 两个 PDB | 姿态 | LightDock | GPL |
| 几何对接和聚类 | 受体和配体 | 前列姿态 | ZDOCK、Piper | — |
| 抗体柔性对接 | 抗原，CDR 可动 | 精修结构 | SnugDock | Rosetta，对 CDR 环采样 |
| 侧链重排和最小化 | 复合物 PDB | 能量更低的结构 | PyRosetta、OpenMM 加 PDBFixer | 工业流程里常见 |
| 显式溶剂分子动力学 | 复合物 | 轨迹 | GROMACS、OpenMM | 贵，留给已经收窄的 lead |

如果第 6 节的共折叠已经给出高置信界面，对接可以省掉，只做 Rosetta relax 或 OpenMM 最小化。共折叠 ipTM 低、但序列本身合理时，再用 HADDOCK 按表位约束重采样姿态。

---

## 8. 步骤 6：亲和力、稳定性和界面分数

给候选排序，决定哪几十条值得合成。从头设计阶段多半是相对排序，不是绝对 K_D。

| 任务 | 输入 | 输出 | 工具 | 备注 |
|------|------|------|------|------|
| 界面物理评分 | 复合物 PDB | 能量、氢键、形状互补 | Rosetta InterfaceAnalyzer、PyRosetta | 学术许可 |
| 结构 ΔΔG | 复合物和突变 | 结合自由能变化 | Rosetta Flex ddG、mCSM-AB | FoldX 不是开源软件 |
| 机器学习 ΔΔG | 结构或序列 | 排序 | GearBind、Graphinity、AttABseq、ProtAttBA | 训练切分方式会决定它能不能外推到新表位 |
| 只看序列的亲和力排序 | 抗体序列加抗原序列 | 配对分数 | AbRank、AbAgIntPre、LlamaAffinity | 还没有结构时先用 |
| 快速界面指标 | 复合物 | 结合概率或粗分 | PRODIGY、DFIRE | 适合初筛 |
| 脱靶的序列同源 | 序列加人蛋白质组 | 同源风险 | BLAST、DIAMOND | 开源 |

建议同时看界面物理分和学习模型的排序，再用 SPR 或 BLI 闭合。只用「按突变切分」训练出来的模型，在全新表位上容易过于自信。

---

## 9. 步骤 7：可开发性和人源化

在尽量保住结合的前提下，去掉聚集、难溶、免疫原性和不天然 motif。可开发性的序列层含义，和 [算法总览](./Antibody_algorithm_overview.md) 里的应用分析层是同一类问题。

| 任务 | 输入 | 输出 | 工具 | 备注 |
|------|------|------|------|------|
| 溶解度 | 序列 | 可溶概率 | SoluProt、DeepSol、ProSo | 序列级快筛 |
| 表面疏水 | PDB | 疏水斑块 | CamSol | 学术免费 |
| 聚集热点 | 序列或结构 | 风险片段 | TANGO、WALTZ、Aggrescan3D | — |
| 治疗性理化画像 | 序列 | TAP 一类指标 | Therapeutic Antibody Profiler、BioPhi | — |
| 人源程度 | 序列 | OASis 的 9-mer、与胚系的距离 | [BioPhi](https://github.com/Merck/BioPhi)（OASis、Sapiens） | MIT，人源化和打分在一起 |
| CDR 移植和回复突变 | 异源序列 | 人源化候选 | BioPhi Humanize、Humatch | — |
| 条件生成人源序列 | 异源序列加约束 | 人源变体 | AbBFN2 | 用元数据做条件 |
| 电荷、pI、粘度代理 | 序列 | 理化量 | BioPhi、IPC、Biopython | 和高浓度制剂有关 |
| 化学降解 motif | 序列 | NG、M、W 等风险位点 | BioPhi 或规则脚本 | 脱酰胺、氧化、异构化 |

大规模合成之前就做这层过滤：TANGO 或 Aggrescan、SoluProt、BioPhi OASis 先去掉明显有问题的序列。鼠源或完全合成、CDR 很极端的序列，要单独做人源化。Sapiens 和 AbBFN2 可以批量出人源化变体。

---

## 10. 步骤 8：定稿和合成前检查

统一编号，检查克隆和表达约束，输出最终 VH/VL 或 VHH 给基因合成。

| 任务 | 输入 | 输出 | 工具 | 备注 |
|------|------|------|------|------|
| 编号是否和设计掩码一致 | 最终序列 | IMGT 或 Kabat 注释 | ANARCI | CDR 边界必须和设计时同一套 |
| 格式拼接 | VH、VL | scFv 或 Fab | 自写脚本、BioPhi | (G4S)n 连接肽的长度靠经验 |
| 密码子优化 | 蛋白序列 | 宿主特异的 DNA | Biopython 生态里的优化器、JCat | 避开稀有密码子和长重复 |
| 酶切位点 | DNA | 报告 | pydna | SnapGene 是商业软件 |
| 信号肽和标签 | 表达系统 | 完整表达盒 | 文献模板、SignalP | 取决于宿主 |

每条 lead 都留下计算溯源：骨架从哪来、MPNN 的种子、用的结构模型和过滤分数。实验失败时才能退回某一步，而不是整条重跑。每个 lead 再留一到两个回复突变，用来救表达或亲和力。

---

## 11. 一体化 pipeline

2024–2025 年把上面多步包进同一条命令的方案，主要是下面几条。

![RFantibody、Germinal、mBER 的流程对比](../img/bioinformatics/antibody-denovo-integrated-pipelines.png)

<p align="center"><em>图 3：三条表位靶向 pipeline 的输入、中间模型和输出格式。</em></p>

| Pipeline | 核心流程 | 更适合的格式 | 许可和依赖 |
|----------|----------|----------------|------------|
| RFantibody | 抗体微调的 RFdiffusion → ProteinMPNN 设计 CDR → RoseTTAFold2 过滤 | Fab、VHH（HLT 格式） | MIT；靠近 Rosetta 生态 |
| Germinal | ColabDesign hallucination → AbMPNN → AF2 或 AF3 共折叠过滤 | VHH、scFv | 代码公开；需要 PyRosetta 和 GPU；可用 AbLang 或 IgLM 的梯度 |
| mBER | 准备模板 → AF-Multimer 反传 → 多指标评估 | VHH（命令行 `mber-vhh`） | 开源，用 YAML 配置模块 |
| DiffAb | 扩散生成 CDR，自带评估 | 接近 Fab 的可变区 | 学术基线，代码公开 |
| ColabDesign 加自写脚本 | AF-design、MPNN、AbLang 自由组合 | 自定义 | 组件多为 Apache 或 MIT |

选型可以先看格式和证据：

- 表位清楚、做纳米抗体：Germinal 或 mBER。
- 要 Fab，并且团队已经在 Rosetta 流程里：RFantibody。
- 已有弱结合复合物，只重设计 CDR：DiffAb 或局部 RFdiffusion，加上 ProteinMPNN，再用 GearBind 排序。
- 没有 GPU、先做原型：IgFold、HADDOCK3、AbLang 采样，再用 BioPhi 过滤。

---

## 12. 按场景走的三条路

![三种场景的推荐工作流](../img/bioinformatics/antibody-denovo-scenario-workflows.png)

<p align="center"><em>图 4：表位靶向的新 VHH、基于已知复合物的 CDR 重设计，以及先序列后结构的低算力路径。</em></p>

### 12.1 表位靶向的新 VHH

抗原结构（AF3 或 Boltz）和 BepiPred、DiscoTope 给出的表位，进入 Germinal 或 mBER。序列用 AbMPNN 或 ProteinMPNN。Boltz 或 AF3 看 ipTM 和界面接触。GearBind 或 PRODIGY 排序。BioPhi 的 OASis 加上 SoluProt 做可开发性。ANARCI 定稿后合成，用 BLI 或 SPR 测。

### 12.2 已有复合物上的 CDR 重设计

从共晶或高置信复合物出发，用 RFdiffusion 重采样局部 CDR，或用 ProteinMPNN 固定框架。IgFold 和 AF3 重新预测。Flex ddG、GearBind 或 AttABseq 排序。实验上做深度突变扫描，或先合成排序最前的十几到二十几条。

### 12.3 算力有限，先序列后结构

AbBFN2 或 IgLM 按条件生成 CDR。AbAgIntPre 或 AbRank 做序列排序。IgFold 看单体，AF2-Multimer 看复合物，HADDOCK 再修姿态，BioPhi 做人源化。

---

## 13. 许可边界

| 组件 | 使用时要单独确认的事 |
|------|----------------------|
| ProteinMPNN、IgFold、AbLang、Boltz、RFantibody | 代码和权重便于本地部署 |
| AlphaFold2、ColabFold、ESMFold | 代码和权重公开；商业使用看各自许可 |
| AlphaFold3 | 代码公开，权重要申请 |
| PyRosetta、Rosetta | 学术免费，商业要授权。Germinal 和部分 RFantibody 步骤会碰到它 |
| FoldX | 商业软件 |
| BepiPred 3.0 | 学术免费，商业使用按 DTU 条款 |

生产流程的架构图上应标出许可链，避免商业化时才发现某一步不能用。

---

## 14. 按步骤检索

| 步骤 | 工具 | 仓库或入口 |
|------|------|------------|
| 表位 | BepiPred 3.0 | [github.com/UberClifford/BepiPred-3.0](https://github.com/UberClifford/BepiPred-3.0) |
| 结构 | ColabFold | [github.com/sokrypton/ColabFold](https://github.com/sokrypton/ColabFold) |
| 结构 | Boltz | [github.com/jwohlwend/boltz](https://github.com/jwohlwend/boltz) |
| 编号 | ANARCI | [github.com/oxpig/ANARCI](https://github.com/oxpig/ANARCI) |
| 数据库 | SAbDab | [opig.stats.ox.ac.uk](https://opig.stats.ox.ac.uk/webapps/newsabdab/sabdab/) |
| 抗体结构 | IgFold | [github.com/Graylab/IgFold](https://github.com/Graylab/IgFold) |
| 序列 | ProteinMPNN | [github.com/dauparas/ProteinMPNN](https://github.com/dauparas/ProteinMPNN) |
| 语言模型 | AbLang | [github.com/oxpig/AbLang](https://github.com/oxpig/AbLang) |
| 生成 | AbBFN2 | [github.com/instadeepai/AbBFN2](https://github.com/instadeepai/AbBFN2) |
| Pipeline | RFantibody | [github.com/RosettaCommons/RFantibody](https://github.com/RosettaCommons/RFantibody) |
| Pipeline | Germinal | [github.com/SantiagoMille/germinal](https://github.com/SantiagoMille/germinal) |
| Pipeline | mBER | [github.com/manifoldbio/mber-open](https://github.com/manifoldbio/mber-open) |
| CDR 扩散 | DiffAb | [github.com/luost26/diffab](https://github.com/luost26/diffab) |
| 对接 | HADDOCK3 | [github.com/haddocking/haddock3](https://github.com/haddocking/haddock3) |
| 人源化 | BioPhi | [github.com/Merck/BioPhi](https://github.com/Merck/BioPhi) |

---

## 小结

计算闭环是：表位锚定，框架固定，骨架和序列生成，结构验证，界面打分，可开发性与人源化，然后实验合成。2024–2025 年的变化是，RFantibody、Germinal、mBER 加上 Boltz、Chai 这类开源共折叠，使「没有共晶、只有序列和表位假设」也能跑起来。CDR-H3 的不确定性、预测界面的误差和训练标签的噪声还在。BLI、SPR 和表达量仍然要做。

先定格式是 VHH 还是 Fab，以及表位证据有多硬，再决定用一体化 pipeline 还是自己搭积木。计算的位置是扩大值得合成的序列空间，压缩湿实验的数量。

工具清单和四张流程图整理自 [Ben-air：抗体从头理性设计开源工具综述](https://www.ben-air.cn/01.%E7%9F%A5%E8%AF%86-40.%E8%9B%8B%E7%99%BD%E5%B7%A5%E7%A8%8B-%E6%8A%97%E4%BD%93/%E6%8A%97%E4%BD%93-04.%E5%B7%A5%E5%85%B7-02.%E6%8A%97%E4%BD%93%E4%BB%8E%E5%A4%B4%E7%90%86%E6%80%A7%E8%AE%BE%E8%AE%A1%E5%BC%80%E6%BA%90%E5%B7%A5%E5%85%B7%E7%BB%BC%E8%BF%B0/)。图 1 至图 4 保留该文原图。

主要文献：

1. Watson J. L. et al. De novo design of protein structure and function with RFdiffusion. *Nature*, 2023.
2. Bennett N. P. et al. Atomically accurate de novo design of antibodies with RFantibody. bioRxiv, 2024.
3. Mille S. et al. Efficient generation of epitope-targeted de novo antibodies with Germinal. bioRxiv, 2025.
4. Swanson K. et al. mBER: Manifold Binder Engineering and Refinement. bioRxiv, 2025.
5. Luo S. et al. Antigen-specific antibody design and optimization with diffusion-based generative models. NeurIPS, 2022.（DiffAb）
6. Ruffolo J. A. et al. Fast, accurate antibody structure prediction from deep learning on massive set of natural antibodies. *Nature Communications*, 2023.（IgFold）
7. Abramson J. et al. Accurate structure prediction of biomolecular interactions with AlphaFold 3. *Nature*, 2024.
8. Wohlwend J. et al. Boltz-1: Democratizing biomolecular interaction modeling. 2024.
9. Prihoda D. et al. BioPhi: A platform for antibody design, humanization, and humanness evaluation. *mAbs*, 2022.
10. Atkinson E. et al. AbBFN2: Antibody sequence generation and labelling with Bayesian flow networks. bioRxiv, 2025.
