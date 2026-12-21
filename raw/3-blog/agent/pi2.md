---
title: "深入理解 Pi：一个 Coding Agent 是如何运行的？"
description: "从一次只读代码审查出发，沿 Pi 源码追踪模型请求、工具执行、事件流与会话恢复，再用一次提交超时解释 Agent Runtime 和工作流引擎的职责边界。"
category: AI Agent
date: 2026-12-21
readTime: 90 分钟
icon: ◎
featured: false
draft: false
---

# Pi

设计理念比较鲜明：

- 尽量保持 Agent Runtime 简单。
- 不把 Agent 的行为完全固化在 Workflow 中。
- 通过工具调用让 LLM 自主决定下一步。
- 通过 Extension、Skill、MCP 等机制扩展能力。
- 让 Agent 的状态、消息和执行过程保持可观察性。

## 目录

- [包结构](#包结构)
- [Coding Agent 需要解决的问题](#coding-agent-需要解决的问题)
- [Pi-mono Architecture](#pi-mono-architecture)
- [Agent Loop](#agent-loop)
- [Agent Event 生命周期](#agent-event-生命周期)
- [Enterprise Agent Runtime](#enterprise-agent-runtime)
- [Pi-AI](#pi-ai)
- [Pi-Agent-core Agent Runtime](#pi-agent-core-agent-runtime)
- [Agent Harness](#agent-harness)
- [Context Management](#context-management)
- [Session、State、Context、Memory](#sessionstatecontextmemory-四者之间的区别)
- [Pi-Tool](#pi-tool)
- [Execution Environment](#execution-environment)
- [Event Stream](#event-stream)
- [Pi Agent Orchestrator](#pi-agent-orchestrator)
- [面试题](#面试题)
- [Reference](#reference)

## 包结构

| 块 | 核心职责 | 面试重要程度 |
| --- | --- | --- |
| `packages/agent` | Agent Loop、状态、工具调用 | 最高 |
| `packages/coding-agent` | 面向编程任务的 Agent 应用 | 最高 |
| `packages/ai` | 多模型 Provider、统一模型调用 | 最高 |
| `packages/tui` | 终端用户交互界面 | 中 |
| `packages/web-ui` | Web 交互界面 | 中 |
| `packages/pods` | 模型推理部署相关能力 | 进阶 |

## Coding Agent 需要解决的问题

| 问题 | Pi 对应能力 |
| --- | --- |
| 如何读取项目文件？ | Read Tool |
| 如何修改代码？ | Edit / Write Tool |
| 如何执行命令？ | Bash Tool |
| 如何搜索代码？ | Grep / Find |
| 如何记住项目约定？ | AGENTS.md / Context Files |
| 如何加载专业工作流？ | Skills |
| 如何扩展工具？ | Extensions |
| 如何恢复历史任务？ | Session |
| 如何处理上下文过长？ | Compaction |
| 如何让用户控制执行？ | Steering / Follow-up |

## Pi-mono Architecture

浅蓝整行是界面和运行时。Coding Agent Application、AI Model Layer 下面是它们各自的模块。

```mermaid
block-beta
columns 6
  ui["User Interface<br/>CLI / TUI / Web UI"]:6
  app["Coding Agent Application"]:6
  session["Session Manager<br/>会话管理"]:3
  ext["Extension System<br/>扩展系统"]:3
  skills["Skills<br/>能力定义"]:3
  mcp["MCP Integration<br/>外部工具接入"]:3
  runtime["Agent Runtime<br/>Agent State / Agent Loop / Tool Execution / Event Stream"]:6
  model["AI Model Layer"]:6
  openai["OpenAI"]:2
  anthropic["Anthropic"]:2
  other["Other Providers"]:2
  env["External Execution Environment<br/>Filesystem / Shell / MCP Servers / APIs"]:6

  style ui fill:#e8eef8,stroke:#d5deee,color:#111827
  style runtime fill:#e8eef8,stroke:#d5deee,color:#111827
  style app fill:#e8eef8,stroke:#d5deee,color:#111827
  style model fill:#e8eef8,stroke:#d5deee,color:#111827
  style session fill:#ffffff,stroke:#e5e7eb,color:#111827
  style ext fill:#ffffff,stroke:#e5e7eb,color:#111827
  style skills fill:#ffffff,stroke:#e5e7eb,color:#111827
  style mcp fill:#ffffff,stroke:#e5e7eb,color:#111827
  style openai fill:#ffffff,stroke:#e5e7eb,color:#111827
  style anthropic fill:#ffffff,stroke:#e5e7eb,color:#111827
  style other fill:#ffffff,stroke:#e5e7eb,color:#111827
  style env fill:#ffffff,stroke:#e5e7eb,color:#111827
```

这里要理解一个核心区别：

- `packages/ai` 解决模型如何统一调用。
- `packages/agent` 解决如何持续运行 Agent。
- `packages/coding-agent` 解决如何将 Agent 变成一个真正可用的编程产品。

核心抽象包括：

| 抽象 | 作用 |
| --- | --- |
| Model | 描述模型、Provider、能力和配置 |
| Message | 统一消息结构 |
| Tool | 统一工具定义和参数 Schema |
| Stream | 统一流式响应 |
| Provider | 处理不同模型厂商的 API 差异 |

## Agent Loop

### 三种使用 LLM 的方式

- LLM API Call
- Workflow
- Agent Loop

| 维度 | 直接调用 | Workflow | Agent Loop |
| --- | --- | --- | --- |
| 决策者 | 用户 | 你的代码 | 模型 |
| 模型调用次数 | 1 次 | N 次（代码控制） | 不确定（模型控制） |
| 核心工作 | 写提示词 | 设计流程 | 定义工具和循环 |
| 模型角色 | 执行者 | 流水线环节 | 自主决策者 |
| 典型场景 | 翻译、摘要 | 文档流水线、RAG | 编程助手、自动化任务 |

Agent 模式的关键区别：步骤之间的流转不再由你写死，而是由模型的输出内容驱动。代码只做两件事——把用户输入和工具结果喂给模型；如果输出里有工具调用请求就执行，没有就认为任务完成。

### Trace & Turn

```text
Trace（agent_start → agent_end）
├── Turn 1：调模型 → 返回 toolUse（读文件）→ 执行 read
├── Turn 2：带结果再调模型 → 返回 toolUse（改文件）→ 执行 edit
└── Turn 3：带结果再调模型 → 返回 stop（无工具调用）→ 结束
```

### stopReason

唯一的信号灯：循环下一步看这个值。模型 API 真正返回三种；`error` 和 `aborted` 由流式层注入。

| stopReason | 含义 | 来源 |
| --- | --- | --- |
| `toolUse` | 模型输出了工具调用 JSON，API 检测到后返回 | 模型 API |
| `stop` | 生成自然终止，没有工具调用 | 模型 API |
| `length` | token 数达到 `maxTokens` 上限，被截断 | 模型 API |
| `error` | 调用过程异常（网络断了、API 报错） | 流式层 catch：`output.stopReason = "error"` |
| `aborted` | 用户主动中止（`AbortSignal` 触发） | 流式层 catch：`output.stopReason = "aborted"` |

### Loop

把它设计成一个持续运行、能够执行工具、接收反馈、修正方向并最终完成任务的循环系统。

Pi 的底层 Loop 和上层 Coding Agent 的职责不同：底层负责执行状态机，上层 `AgentSession` 负责 Session 持久化、Compaction、扩展和应用级调度。

Loop 实际上只看一件事——模型输出里有没有工具调用。

它实际上是经典的 ReAct 模式：

1. Think：理解任务，决定行动。
2. Act：调用工具执行。
3. Observe：观察工具返回结果。
4. Think Again：根据结果继续决策。

双层 While Loop：

- 第一层：Outer Loop（任务继续机制），负责处理 Follow-up Message。
- 第二层：Inner Loop（工具执行机制），负责处理 LLM 和 Tool 之间的循环。

```js
async function runLoop() {
  // Outer Loop
  while (true) {
    // Inner Loop
    while (hasMoreToolCalls || hasSteeringMessages) {
      // 1. 注入用户干预消息
      injectSteeringMessages();

      // 2. 调用 LLM
      const response = await callLLM();

      // 3. 判断是否有工具调用
      if (response.toolCalls.length > 0) {
        // 4. 执行工具
        const results = await executeTools(response.toolCalls);

        // 5. 将工具结果写入 Context
        appendToolResults(results);

        // 6. 继续 Inner Loop
        continue;
      }

      // 没有工具调用，当前执行阶段结束
      break;
    }

    // 7. 检查 Follow-up 队列
    const followUps = drainFollowUpQueue();

    if (followUps.length === 0) {
      break;
    }

    appendMessages(followUps);
  }
}
```

### Steering 和 Follow-up 双队列

**Steering Queue**：执行中干预。Agent 还在执行任务，用户临时改变方向或补充指令。例如：先别修改代码，先解释问题。

**Follow-up Queue**：任务后续。Agent 自然结束后，用户追加新的任务。例如：接着帮我写单元测试。

| 对比 | Steering | Follow-up |
| --- | --- | --- |
| 触发时机 | Agent 执行期间 | Agent 自然停止后 |
| 注入位置 | Inner Loop | Outer Loop |
| 主要作用 | 改变当前任务方向 | 开始后续任务 |
| 是否复用 Context | 是 | 是 |

**场景**

Agent 正在修改一个文件，用户突然说：

> 停一下，不要修改这个文件，先分析一下对其他模块的影响。

Steering 会把这条消息注入下一次 LLM 调用的上下文。它通常不会强行中断已经开始的工具调用，而是在当前工具批次结束后处理干预消息。这样 Agent 可以交互式控制，不必等整个任务跑完。

![Agent.prompt、Agent State、Agent Loop 与事件](../img/agent/pi-agent-runtime.png)

![Pi Agent Loop 分层设计](../img/agent/pi-agent-loop-layers.png)

额外增加三个企业级能力：

1. Execution Guard：最大执行时间、最大工具调用次数、Token Budget、成本限制。
2. Permission Engine：工具白名单、读写权限、危险操作人工确认。
3. Recovery Engine：工具超时、失败重试、任务恢复、幂等控制。

Pi Agent Loop 最值得学习的是下面四点：

| 设计 | 解决的问题 |
| --- | --- |
| 双层 While Loop | 区分工具执行和任务续接 |
| Steering / Follow-up | 用户可以在任务执行过程中干预 |
| Sequential / Parallel | 平衡执行安全性与效率 |
| Event-driven Architecture | 解耦 Agent Runtime 和前端 UI |

### Tool Execution

Pi 支持两种执行策略。

**1. Sequential（串行执行）**

```text
Tool A → Tool B → Tool C
```

A 完成后执行 B，B 完成后执行 C。

适用场景：

- 修改文件
- 执行命令
- 数据库写入
- 存在依赖关系的操作

**2. Parallel（并行执行）**

```text
LLM
├── Read A
├── Read B
└── Read C
        ↓
汇总 Tool Results → LLM
```

独立工具同时执行，结果汇总后交给 LLM。

适用场景：

- 同时读取多个文件
- 查询多个独立数据源
- 并行检索文档

### 退出条件

Pi 并不是无限执行，它有明确的退出条件。

| 条件 | 处理方式 |
| --- | --- |
| LLM 返回 `end_turn` | 当前任务自然结束 |
| LLM 返回 `error` | 异常退出 |
| LLM 返回 `aborted` | 中止执行 |
| 用户调用 `agent.stop()` | 主动停止 |
| 工具批次全部返回 `terminate: true` | 结束当前循环 |

## Agent Event 生命周期

| Event | 前端可以展示什么 |
| --- | --- |
| `agent_start` | Agent 开始工作 |
| `turn_start` | 新一轮推理开始 |
| `message_start` | 开始接收模型响应 |
| `message_update` | 实时展示文本、Thinking、Tool Call |
| `message_end` | 模型响应完成 |
| `tool_execution_start` | 工具开始执行 |
| `tool_execution_update` | 工具执行进度 |
| `tool_execution_end` | 工具执行完成 |
| `turn_end` | 当前 Turn 结束 |
| `agent_end` | 整个 Agent 运行结束 |

这样，前端不需要自己推断 Agent 在干什么，只需要订阅 Event Stream 即可。

## Enterprise Agent Runtime

浅蓝整行是入口和循环。

```mermaid
block-beta
columns 6
  api["Agent API / Session Manager<br/>创建任务、会话管理、用户交互"]:6
  state["Agent State<br/>Messages / Context"]:3
  queue["Queue Manager<br/>Steering / Follow-up"]:3
  loop["Agent Loop Engine<br/>LLM → Decision → Tool Calls → Observation → Continue"]:6
  tool["Tool Runtime<br/>MCP / Skills / API / Python"]:3
  ctx["Context Manager<br/>Memory / RAG / Compaction"]:3
  bus["Event Bus + Persistence<br/>Event Stream / Session JSONL / Audit Log"]:6

  style api fill:#e8eef8,stroke:#d5deee,color:#111827
  style loop fill:#e8eef8,stroke:#d5deee,color:#111827
  style state fill:#ffffff,stroke:#e5e7eb,color:#111827
  style queue fill:#ffffff,stroke:#e5e7eb,color:#111827
  style tool fill:#ffffff,stroke:#e5e7eb,color:#111827
  style ctx fill:#ffffff,stroke:#e5e7eb,color:#111827
  style bus fill:#ffffff,stroke:#e5e7eb,color:#111827
```

建议额外增加三个企业级能力：

1. **Execution Guard**：最大执行时间、最大工具调用次数、Token Budget、成本限制。
2. **Permission Engine**：工具白名单、读写权限、危险操作人工确认。
3. **Recovery Engine**：工具超时、失败重试、任务恢复、幂等控制。

## Pi-AI

Pi 的解决思路：统一 LLM API。

| 抽象 | 作用 |
| --- | --- |
| Model | 描述模型、Provider、能力和配置 |
| Message | 统一消息结构 |
| Tool | 统一工具定义和参数 Schema |
| Stream | 统一流式响应 |
| Provider | 处理不同模型厂商的 API 差异 |

## Pi-Agent-core Agent Runtime

先区分两个概念：

- **Agent**：管理状态、工具、消息和执行。
- **Agent Loop**：实际执行 LLM → Tool → Observation 的循环。

### Agent State

```ts
interface AgentState {
  systemPrompt: string;
  model: Model;
  thinkingLevel: ThinkingLevel;
  tools: AgentTool[];
  messages: AgentMessage[];
  isStreaming: boolean;
  streamMessage?: AssistantMessage;
}
```

Agent State 是 Agent 决策的基础，而不是单纯的聊天历史。

### Agent Loop

Agent Loop 理解为一个状态机，而不是一个简单的函数。Agent 与传统 Chatbot 最大的区别之一就是能够执行外部动作。

### Tool Calling

一个 Tool 通常包括：

```ts
interface AgentTool {
  name: string;
  description: string;
  parameters: JSONSchema;

  execute(
    toolCallId: string,
    params: unknown,
    signal?: AbortSignal
  ): Promise<ToolResult>;
}
```

三个工程问题：

1. **参数验证**：LLM 生成的 JSON 不一定合法。
2. **权限控制**：不能允许 LLM 随意读写所有文件。
3. **执行隔离**：Shell、Python 等工具需要安全边界。

### Tool Call 生命周期

| 步骤 | 内容 |
| --- | --- |
| LLM 生成 Tool Call | 模型决定调用工具，生成工具名称和参数 |
| 参数解析和校验 | 检查 JSON、Schema 和工具是否存在 |
| Before Tool Hook | 权限检查、操作拦截、人工确认 |
| Tool Execution | 执行工具，支持取消和超时控制 |
| After Tool Hook | 记录审计、处理执行结果 |
| Tool Result 写入 Context | 模型下一轮能够观察工具执行结果 |

Tool Call 与 Tool Result 必须通过 Tool Call ID 关联。模型可能一次返回多个工具调用，工具结果必须对应正确的调用，否则消息历史就会混乱。

## Agent Harness

Agent Core 只负责运行 Agent，真实产品还要处理：

- Session 持久化
- 工具和资源管理
- 上下文压缩
- 模型切换
- 生命周期管理
- 执行环境抽象
- 错误恢复

这些逻辑如果都塞进 Agent Loop，Agent Core 会越来越复杂。因此在 Runtime 外面加一层 Orchestration / Harness。

Agent Core 是发动机。Agent Harness 负责管理发动机、燃料、运行环境和任务生命周期。

| 对比 | Agent Core | Agent Harness |
| --- | --- | --- |
| 职责 | 负责执行 | 负责运行管理 |
| 包含 | LLM 调用、Tool Calling、消息状态、Agent Loop、Streaming Events | Session 生命周期、Context 管理、Resource Loader、Execution Environment、持久化和恢复、生命周期协调 |

### Session Management

Pi 的 Session 设计主要解决三个问题：

| 能力 | 作用 |
| --- | --- |
| Persistence | 持久化对话和执行记录 |
| Resume | 恢复之前的工作 |
| Branching | 从历史节点创建新的执行分支 |

同一个项目的多个 Agent Session 可以集中管理，而不同项目的会话相互隔离。

### 为什么 Pi 使用 JSONL Session？

JSONL 是 JSON Lines，每一行是一条独立 JSON 记录。Pi 的 Session 文件并不是一个完整的大 JSON 对象，而是一行一条 JSON Entry。

采用追加式记录的优点：

- 可以持续追加消息。
- 不需要每次重写完整 Session。
- 能够保留完整执行轨迹。
- 容易实现历史恢复和分支导航。
- 便于排查 Agent 的错误。

### Session Branching：非常值得研究的功能

Pi Session 对话与 Chat History 有什么区别？

Session 不应该只被设计为一张聊天记录表。对于 Agent 系统，Session 还应该承载执行状态、工具调用轨迹、上下文快照和分支关系。这样才能支持恢复、审计、回放和不同执行方案的比较。

### Session Header

每个 Session 文件第一行是 Header。

```ts
interface SessionHeader {
  type: "session";
  version: number;
  id: string;
  timestamp: string;
  cwd: string;
  parentSession?: string;
}
```

字段解释：

- `version`：文件格式版本。
- `id`：Session 唯一 ID。
- `timestamp`：创建时间。
- `cwd`：工作目录。
- `parentSession`：如果由其他 Session Fork 而来，记录来源。

Header 不参与 Session Tree，不具有 `parentId`。

### Message Entry

这是最核心的数据类型。

Pi 不仅保存普通的 User / Assistant Message，也保存 Tool Call 和 Tool Result。其内部的 AgentMessage 包含：

| Role | 存储内容 |
| --- | --- |
| `user` | 用户输入 |
| `assistant` | AI 回复、Thinking、Tool Call |
| `toolResult` | 工具执行结果 |
| `bashExecution` | Bash 命令及执行输出 |
| `custom` | Extension 自定义消息 |
| `branchSummary` | 分支切换时生成的摘要 |
| `compactionSummary` | 上下文压缩摘要 |

```ts
interface AssistantMessage {
  role: "assistant";
  content: ContentBlock[];
  provider: string;
  model: string;
  api: string;
  usage: {
    input: number;
    output: number;
    cacheRead: number;
    cacheWrite: number;
    totalTokens: number;
    cost: {
      input: number;
      output: number;
      cacheRead: number;
      cacheWrite: number;
      total: number;
    };
  };
  stopReason: string;
  timestamp: number;
}
```

### Metadata Entry

Pi 还保存一些不属于普通对话的状态信息。

| Entry Type | 作用 |
| --- | --- |
| `model_change` | 记录模型切换 |
| `thinking_level_change` | 记录推理级别变化 |
| `compaction` | 记录上下文压缩 |
| `branch_summary` | 记录分支摘要 |
| `custom` | Extension 持久化状态 |
| `custom_message` | Extension 注入上下文 |
| `label` | 给历史节点打标签 |
| `session_info` | Session 名称等元数据 |

为什么不直接把这些内容放在一个 Session Metadata JSON 中？因为这些信息也可能随着对话不断变化。

通过 Entry 记录，可以知道：

- 什么时候切换模型
- 什么时候改变 Thinking Level
- 什么时候压缩上下文
- 在哪个历史节点添加了标签

这种设计让 Session 不只是当前状态，也保留了状态演变过程。

### 传统线性历史

传统聊天记录里，所有消息只有一条线性历史：

1. User：方案 A
2. Assistant：建议使用 PostgreSQL
3. User：继续开发
4. Assistant：完成 PostgreSQL 实现
5. User：改成 MongoDB
6. Assistant：完成 MongoDB 实现

如果要回到第 3 条，换一种技术方案重来，线性 List 只有两种做法：

1. 删掉后面的消息。原来的 PostgreSQL 实现记录就没了。
2. 新建一个 Session。前面的上下文要再复制一份，两条历史还连不起来。

### Session Tree

每条 Entry 都有三个核心字段：

```ts
interface SessionEntryBase {
  type: string;
  id: string;
  parentId: string | null;
  timestamp: string;
}
```

其中最重要的是：

- `id`：当前节点 ID。
- `parentId`：父节点 ID。
- `timestamp`：创建时间。

同一个 Session 可以长成下面这样。D 的父节点是 C，E 的父节点是 B，所以从 B 分出两条支路：

| Entry | id | parentId | 内容 |
| --- | --- | --- | --- |
| User A | A | null | 检查项目代码 |
| Assistant A | B | A | 分析项目结构 |
| User B | C | B | 方案 A：PostgreSQL |
| Assistant B | D | C | Branch A |
| User C | E | B | 方案 B：MongoDB |
| Assistant C | F | E | Branch B |

```text
A · User A          检查项目代码
└── B · Assistant A  分析项目结构
    ├── C · User B          方案 A：PostgreSQL
    │   └── D · Assistant B  Branch A
    └── E · User C          方案 B：MongoDB
        └── F · Assistant C  Branch B
```

![Session Tree：同一文件里的两条分支](../img/agent/pi-session-tree.png)

Pi 不需要复制整份历史记录，就能在同一个 Session 文件里保存多个分支。每条记录只保存自己的父节点 ID。从某个节点重放时，沿着 `parentId` 走到根，就是那一条分支的上下文。

### Leaf：当前分支指针

Tree 有很多分支，但 Agent 必须知道当前应该从哪里继续，因此需要 `leafId`。

两个容易混在一起的指针：

- `parentSession`：Session 与另一个 Session 文件之间的来源关系。
- `parentId`：同一个 Session 文件内部 Entry 之间的树形关系。

文件里有很多分支。恢复时，Agent 怎么知道该把哪些消息发给 LLM？从当前 Leaf 开始，沿着 `parentId` 一直向上回溯，得到的就是当前分支的历史路径。

### Compaction 如何参与 Context 重建

假设原来的历史是：

```text
A → B → C → D → E → F → G
```

上下文过长时，Pi 会插入一个 Compaction Entry。H 挂在 E 下面，摘要替换更早的一段历史：

```text
A → B → C → D → E → H → F → G
                    │
                    Compaction Summary
```

H 记录成：

```json
{
  "type": "compaction",
  "id": "H",
  "parentId": "E",
  "summary": "之前完成了项目初始化、数据库设计和接口开发",
  "firstKeptEntryId": "C",
  "tokensBefore": 50000
}
```

`firstKeptEntryId` 告诉 Context Builder 三件事：

- 压缩摘要代表更早的历史。
- 从指定节点开始保留原始消息。
- 这个节点之后的消息继续按原样加入上下文。

恢复后发给 LLM 的内容，是按 Compaction 规则重新拼出来的，不是把 Session 文件里的每一条都送进去。原始 Session 文件仍然留着：Compaction 改变的是模型看到的上下文，不是删掉历史。

Pi 不只是保存用户和 AI 的对话，而是把 Agent 的执行过程保存成一棵可以恢复、回溯和分支的 Session Tree。

Pi 的 Session 更接近一个追加式事件日志（Append-only Event Log）加上树形导航结构，而不是传统的 Chat History 表。

### 存储架构

![一个 Session Lifecycle](../img/agent/pi-session-lifecycle.png)

这套设计有三个核心特征：

1. **JSONL**：记录以追加方式持久化。
2. **Tree**：通过父子关系组织历史节点。
3. **Replay**：通过历史记录重建当前 Agent Context。

### 生命周期

**1. 创建一个新的 Session**

初始化时：

1. 生成 Session ID。
2. 创建 JSONL 文件。
3. 写入 Session Header。
4. 初始化 Entry Tree。
5. 初始化当前 Leaf。

**2. 用户发送消息**

```text
User Message
    ↓
Create Entry
    ↓
Generate Entry ID
    ↓
Set parentId = current leaf
    ↓
Append JSONL
    ↓
Update leaf
```

**3. Agent 执行 Tool**

```text
Assistant Tool Call
    ↓
Tool Execution
    ↓
Tool Result
```

Tool Call 和 Tool Result 都会追加到 Session。Agent 退出后，之前的工具执行轨迹还在。

**4. 用户重新打开 Session**

从当前 Leaf 沿着 `parentId` 回溯，按 Compaction 规则重建发给 LLM 的上下文。

### SessionManager 的主要 API

| 方法 | 作用 |
| --- | --- |
| `create()` | 创建 Session |
| `open()` | 打开已有 Session |
| `continueRecent()` | 恢复最近 Session |
| `inMemory()` | 创建内存 Session |
| `appendMessage()` | 添加消息 |
| `appendCompaction()` | 添加压缩记录 |
| `getBranch()` | 获取某个节点的祖先路径 |
| `getTree()` | 获取完整树结构 |
| `branch()` | 切换当前历史分支 |
| `buildSessionContext()` | 重建 LLM Context |
| `createBranchedSession()` | 从分支创建新 Session |

## Context Management

如何解决上下文爆炸？Context Window 通常包含：

- System Prompt
- Tool definitions
- Result
- Skills
- MCP & Dynamic tools
- Subagent Definitions
- History chat
- Tool Result
- 当前任务预留空间

一旦超过模型限制，Agent 就无法继续正常调用模型。

### Compaction

把历史消息压缩成摘要，同时保留最近的消息，使 Agent 可以继续工作。

Compaction 执行流程：

![Compaction 执行流程](../img/agent/pi-compaction-flow.png)

Compaction 是有损的。如果把重要的错误日志、文件路径、用户约束压缩掉，Agent 可能会遗忘关键事实。

所以企业级 Agent 最好同时采用：

- 最近消息保留。
- 任务摘要。
- 关键决策持久化。
- 文件和工具结果按需重新读取。
- 长期 Memory 与短期 Context 分离。

Pi 的 Session JSONL 保留历史数据，压缩并不意味着把原始历史全部删除；可以通过 Session Tree 回看之前的分支和记录。

### Skill：教 Agent 如何完成任务

Skill 更像是一份可按需加载的专业知识和工作流程说明。

```text
skills/
  antibody-analysis/
    SKILL.md
    references/
      imgt-numbering.md
    scripts/
      sequence_qc.py
```

```markdown
---
name: antibody-analysis
description: Analyze antibody sequences.
---

When analyzing antibody sequences:

1. Identify heavy and light chains.
2. Perform sequence numbering.
3. Annotate CDR regions.
4. Check conserved cysteine residues.
5. Generate QC results.
```

Pi 可以根据 Skill 的名称和描述判断是否需要使用它，再加载完整指令。这是一种按需加载机制，可以减少 System Prompt 的负担。

### Extensions：改变 Agent 的运行能力

它比 Skill 更强大，因为它能够直接介入 Agent 生命周期。Extensions 可以实现：

- 注册自定义工具。
- 修改 System Prompt。
- 监听 Agent 生命周期事件。
- 实现工具权限控制。
- 自定义 UI。
- 实现 Subagent。
- 接入外部系统。

### MCP：连接外部工具和数据源

MCP 主要解决 Agent 与外部工具服务之间的标准化连接问题。MCP 不负责 Agent 的自主推理，也不负责完整的任务编排。它主要负责标准化地发现和调用外部能力。

#### Skill、Extension、MCP 的区别

| 维度 | Skill | Extension | MCP |
| --- | --- | --- | --- |
| 本质 | 指令和资源 | 运行时插件 | 工具通信协议 |
| 是否包含代码 | 可以包含脚本 | TypeScript 代码 | Server 可实现业务代码 |
| 是否直接注册工具 | 否，通常不直接注册 | 可以 | Server 暴露工具 |
| 是否干预生命周期 | 否 | 是 | 否 |
| 是否适合复用 | 高 | 高 | 高 |
| 典型用途 | 专业工作流程 | 扩展 Agent 行为 | 接入外部系统 |

#### 以抗体序列分析系统为例

| 机制 | 名称 | 作用 |
| --- | --- | --- |
| Skill | Antibody Analysis | 告诉 Agent 如何执行抗体序列注释、CDR 分析、QC |
| Extension | Antibody Tool Registration | 注册 `analyze_sequence` 工具，拦截不符合规范的参数 |
| MCP | Bioinformatics Server | 对接内部序列数据库、Benchmark Dataset 和实验数据系统 |

这三个概念组合起来，就能构建一个具有专业知识、可执行能力和外部连接能力的 Agent。

## Session、State、Context、Memory 四者之间的区别

- **Session**：一次交互过程的持久化记录，回答“发生过什么？”
- **Agent State**：Agent 当前运行时的状态，回答“现在处于什么状态？”
- **Context**：当前这一次模型调用实际能看到的信息，回答“模型现在知道什么？”
- **Memory**：从历史中提取、整理并在未来重新使用的信息，回答“哪些过去的信息值得长期保留？”

Pi 理解为一个从“持久化历史”到“模型输入”的分层系统。Memory 是长期知识层。

![Memory、Session、Context 与 Agent State](../img/agent/pi-session-state-context-memory.png)

### 1. Session：Agent 的持久化经历

Session 解决的问题是：如果程序退出了，明天重新打开 Pi，能不能知道昨天发生了什么，并从某个历史节点继续？

### 2. Agent State：Agent 当前运行时状态

Agent State 解决的问题是：Agent 此刻运行到哪里了？正在使用哪个模型？有哪些工具？是否正在生成？有没有待处理的 Tool Call？

可以分成三类：

| 类型 | 字段 | 意义 |
| --- | --- | --- |
| 配置状态 | `model`、`thinkingLevel`、`tools` | 当前使用什么模型、思考等级和工具 |
| 执行状态 | `isStreaming`、`streamingMessage`、`pendingToolCalls`、`errorMessage` | 当前是否正在运行、执行到哪里、是否报错 |
| 消息状态 | `messages`、`systemPrompt` | Agent 当前消息与系统提示 |

### 3. Context：本轮 LLM 真正看到的信息

Context 解决的问题是：Agent 有很多历史，但这一次调用模型时，究竟把哪些内容交给了 LLM？

Pi 会从当前活跃分支构建 Session Context，并处理 Compaction。它还会组合系统提示和工具声明等内容，形成模型请求所需的消息结构。

```text
LLM Context
│
├── System Prompt
│   ├── Agent 基础指令
│   ├── 项目规则
│   ├── 用户配置
│   └── Skills / Tool Guidelines
│
├── Conversation Messages
│   ├── 历史摘要
│   ├── 保留的历史消息
│   ├── 当前用户消息
│   └── 当前 Agent 消息
│
└── Tool Definitions
    ├── read_file
    ├── write_file
    ├── bash
    └── 其他可用工具
```

Context 是一次模型调用的输入视图，而不是一份独立的长期存储。

### 4. Memory：值得跨时间保留的知识

Memory 解决的问题是：哪些信息在当前对话结束以后，仍然值得 Agent 在下次对话中记住？

### 完整生命周期

1. **用户输入**  
   创建或继续 Session，追加用户消息。
2. **Agent 初始化 / 更新 State**  
   载入模型、工具、消息及执行状态。
3. **Context 构建**  
   从 Session 选择活跃分支，应用压缩策略，结合当前资源。
4. **LLM 推理和 Tool Execution**  
   更新 Agent State，产生 Assistant 消息、Tool Call 和 Tool Result。
5. **Session 持久化**  
   记录最终消息和相关元数据。
6. **Memory 提取与更新（可选扩展）**  
   将值得复用的事实、偏好和经验写入长期存储。
7. **下一次 Session**  
   按任务检索 Memory，将相关知识重新注入 Context。

| 维度 | Session | Agent State | Context | Memory |
| --- | --- | --- | --- | --- |
| 本质 | 历史记录 | 运行时状态 | 模型输入视图 | 可复用知识 |
| 生命周期 | 跨重启 | 当前运行实例 | 单次或多次模型请求 | 跨 Session |
| 主要存储 | JSONL / 内存 | 内存 | 请求消息结构 | 文件 / DB / 向量库 |
| 是否完整 | 记录历史轨迹 | 当前状态 | 有选择的内容 | 精选信息 |
| 是否直接给 LLM | 不直接 | 不直接 | 是 | 需检索后注入 |
| 典型功能 | Resume、Fork、Tree | Streaming、Tool Call | Token 管理、Prompt 构建 | 用户偏好、项目知识 |

四个概念最重要的边界：

1. Session 保存的是经历，不保证每一段经历都进入 Context。
2. Agent State 保存的是运行时状态，不保证程序退出后还存在。
3. Context 是当前模型输入，不保证它会被长期保存。
4. Memory 保存的是可复用信息，不应该等同于完整对话历史。

### 四个概念，一句话区分

| 概念 | 一句话 | 要回答的问题 |
| --- | --- | --- |
| Session | What happened? | 发生过什么，历史如何保存和恢复？ |
| Agent State | What is happening now? | Agent 当前正在做什么，运行状态如何？ |
| Context | What does the model see now? | 当前这一次推理，模型能够看到什么？ |
| Memory | What should be remembered? | 哪些知识值得保留，供未来任务使用？ |

```text
用户输入 → Session 记录 → Context 重建 → Agent State 更新 → LLM 请求 → Tool Call → Tool Result → 新 Context
```

Pi 并不是把 JSONL 文件直接发送给模型，而是先从 Session 中选出当前有效的历史路径，再转换成 Agent 消息，最后由 Agent Runtime 组织模型请求。

中间至少存在三个不同的数据形态：

1. 持久化的 Session Entries。
2. Agent Runtime 中的 `AgentMessage[]`。
3. 发给模型提供商的请求消息及工具定义。

### 第一步：先分清楚两个核心类

在 `packages/coding-agent` 中，最重要的两个类是：

| 类 | 职责 | 你可以把它理解为 |
| --- | --- | --- |
| `SessionManager` | Session 文件、Entry Tree、分支、历史消息重建 | 历史数据库管理器 |
| `AgentSession` | Agent 生命周期、Prompt、工具配置、事件监听、Compaction、Session 同步 | Agent 应用层控制器 |

`AgentSession` 的构造函数接收 `agent`、`sessionManager`、`settingsManager`、`resourceLoader`、`modelRegistry` 等对象。它会订阅 Agent 事件，并构建运行环境。也就是说，`AgentSession` 是把底层 Agent Runtime 与上层 Coding Agent 能力连接起来的协调层。

```text
Coding Agent Application
        │
        ▼
    AgentSession
        │
        ├── Agent
        │     └── Agent Runtime
        │
        ├── SessionManager
        │     └── JSONL Session
        │
        ├── ResourceLoader
        │     ├── AGENTS.md
        │     ├── Skills
        │     └── System Prompt Resources
        │
        ├── ExtensionRunner
        │
        ├── SettingsManager
        │
        └── ModelRegistry
```

### 第二步：Session 如何恢复成 Agent Messages？

假设你退出 Pi 后，第二天重新打开昨天的 Session。在 `AgentSession.switchSession()` 中，可以看到以下过程：

1. 断开当前 Agent 事件订阅。
2. Abort 正在执行的任务，并等待 Agent 空闲。
3. 清理 steering / follow-up 等待队列。
4. 切换 Session 文件。
5. 调用 `buildSessionContext()`。
6. 调用 `agent.replaceMessages()` 恢复消息。
7. 根据 Session 中的记录恢复模型。
8. 恢复 Thinking Level。
9. 重新连接 Agent 事件订阅。

这是源码中的实际恢复逻辑，而不是简单地重新读取 JSONL 文件后直接传给模型。

为什么要有 `buildSessionContext()`？因为 Session JSONL 中的内容并不全是模型消息。

```text
Session Entries
│
├── session header
├── user message
├── assistant message
├── model change
├── tool result
├── custom entry
├── compaction
├── branch summary
└── label
```

其中有些内容需要参与模型上下文，有些只是 Session 管理元数据。

![Session 到 Agent Messages 的转换](../img/agent/pi-session-context-build.png)

`buildSessionContext()` 返回的 messages 是 Agent 消息历史，不是最终发给模型的完整请求。System Prompt、当前用户输入和工具定义仍有各自的构建过程。

### 第三步：System Prompt 是怎么构建的？

Pi 的 `AgentSession` 使用 `ResourceLoader` 加载资源，再通过 `buildSystemPrompt()` 构建基础 System Prompt。

```ts
const loaderSystemPrompt =
  this._resourceLoader.getSystemPrompt();

const loaderAppendSystemPrompt =
  this._resourceLoader.getAppendSystemPrompt();

const loadedSkills =
  this._resourceLoader.getSkills().skills;

const loadedContextFiles =
  this._resourceLoader.getAgentsFiles().agentsFiles;

return buildSystemPrompt({
  cwd: this._cwd,
  skills: loadedSkills,
  contextFiles: loadedContextFiles,
  customPrompt: loaderSystemPrompt,
  appendSystemPrompt,
  selectedTools: validToolNames,
  toolSnippets,
  promptGuidelines,
});
```

这段逻辑很值得研究。它说明 Pi 的 System Prompt 并非只有一段固定字符串，而是组合多个资源生成的。

可以拆成五类：

| 组成 | 来源 | 作用 |
| --- | --- | --- |
| Base Prompt | Pi 默认提示词 | Agent 基础行为 |
| Context Files | AGENTS.md 等 | 项目约束和规则 |
| Skills | Skill 资源 | 可调用的专业任务知识 |
| Custom Prompt | 用户自定义 System Prompt | 自定义 Agent 行为 |
| Tool Guidelines | 工具配置和提示片段 | 指导模型如何使用工具 |

例如：

```text
System Prompt
│
├── You are a coding agent.
│
├── Project Context
│   ├── Use TypeScript
│   ├── Follow project conventions
│   └── Do not modify protected files
│
├── Skills
│   └── Database migration instructions
│
└── Tool Guidelines
    ├── read_file usage
    ├── edit_file usage
    └── bash usage
```

这里最重要的区别是：Context Files 和 Skills 不属于 Session 对话历史。它们是由资源加载机制提供的外部上下文资源。它们可以影响模型行为，但不应该被误认为是历史消息。

### 第四步：用户输入如何真正进入 Context？

现在看 `AgentSession.prompt()`，它是一次用户请求进入 Agent Runtime 的重要入口。

```ts
async prompt(
  text: string,
  options?: PromptOptions
): Promise<void>
```

它不是收到文本就直接调用 LLM，而是先经过一系列处理。

#### 1. 输入预处理

主要流程：

```text
User Input
    │
    ▼
Extension Command Interception
    │
    ▼
Extension Input Handler
    │
    ▼
Skill Command Expansion
    │
    ▼
Prompt Template Expansion
    │
    ▼
Streaming Queue Check
    │
    ▼
Context Overflow / Compaction Check
```

具体来看：

| 步骤 | 作用 |
| --- | --- |
| Extension Command | 检查是否是扩展命令 |
| Input Handler | 允许 Extension 拦截或转换用户输入 |
| Skill Expansion | 将 `/skill:name` 展开为 Skill 内容 |
| Prompt Template | 展开文件模板 |
| Streaming Queue | 判断 Agent 是否正在运行 |
| Compaction Check | 必要时压缩历史上下文 |

这里有个有意思的设计：如果 Agent 正在 Streaming，Pi 不一定立刻把新消息加入当前模型请求，而是根据 `streamingBehavior` 将其放入 steer 或 followUp 队列。这说明 Agent State 中除了消息，还有调度状态。

#### 2. 构建本次输入消息

完成预处理后，Pi 会构建：

```ts
const messages: AgentMessage[] = [];

messages.push({
  role: "user",
  content: userContent,
  timestamp: Date.now(),
});
```

接下来会将待处理的 next-turn 消息加入本次输入：

```ts
for (const msg of this._pendingNextTurnMessages) {
  messages.push(msg);
}

this._pendingNextTurnMessages = [];
```

然后触发 Extension 的 `before_agent_start` 事件。Extension 可以：

- 添加自定义消息；
- 修改本轮 System Prompt；
- 向本轮请求注入额外上下文。

最后：

```ts
await this.agent.prompt(messages);
await this.waitForRetry();
```

Coding Agent 层进入底层 Agent Runtime 的边界：

![AgentSession.prompt 进入 Agent Runtime 的流程](../img/agent/pi-coding-agent-runtime-boundary.png)

`AgentSession.prompt()` 中创建的 messages 是本轮新增消息，不是全部历史。此前恢复或持续维护的消息已经在 Agent Runtime 中。

```text
AgentMessages_t = AgentMessages_{t-1} + NewMessages_t
```

### 第五步：Agent Runtime 如何运行 Agent Loop？

到这里，我们已经从 Coding Agent 层进入 `packages/agent`。这一层负责真正的 Agent 执行。

核心逻辑可以抽象成：

```text
Agent.prompt()
    │
    ▼
Append User Message
    │
    ▼
LLM Request
    │
    ▼
Assistant Response
    │
    ├── Text Response
    │       └── End
    │
    └── Tool Calls
            │
            ▼
        Execute Tools
            │
            ▼
        Append Tool Results
            │
            ▼
        LLM Request Again
            │
            ▼
        Final Response
```

为什么 Tool Call 会触发下一轮 LLM？

```text
LLM → Tool → LLM → Tool → LLM → Final
```

Agent State 在这里如何变化？可以这样理解：

| 时刻 | messages | isStreaming | pendingToolCalls |
| --- | --- | --- | --- |
| 初始 | 历史消息 | `false` | 空 |
| 用户输入 | 新增 User Message | `true` | 空 |
| 模型返回 Tool Call | 新增 Assistant Message | `true` | 包含 Tool Call ID |
| 工具执行中 | 保留调用消息 | `true` | 待完成 |
| 工具执行完成 | 新增 Tool Result | `true` | 清理已完成调用 |
| 最终回复 | 新增 Assistant Message | `false` | 空 |

这些字段是 Agent Runtime 的运行时状态，不是每个状态变化都会成为独立的 Session Entry。

### 第六步：Agent 的消息如何写回 Session？

这是 Pi 设计中非常值得学习的地方。`AgentSession` 在构造时会订阅 Agent 事件：

```ts
this._unsubscribeAgent =
  this.agent.subscribe(this._handleAgentEvent);
```

随后 `_handleAgentEvent()` 将事件放入一个 Promise 队列，交给 `_processAgentEvent()` 顺序处理。其中，消息持久化主要发生在 `message_end` 事件。

```ts
if (event.type === "message_end") {
  if (event.message.role === "custom") {
    this.sessionManager.appendCustomMessageEntry(...);
  } else if (
    event.message.role === "user" ||
    event.message.role === "assistant" ||
    event.message.role === "toolResult"
  ) {
    this.sessionManager.appendMessage(event.message);
  }
}
```

其他类型，例如 `bashExecution`、`compactionSummary` 和 `branchSummary`，由相应的专门逻辑持久化。

![Event-driven Persistence：Agent 消息写回 Session](../img/agent/pi-event-driven-persistence.png)

1. Agent Runtime 负责产生执行事件，`AgentSession` 负责监听并协调持久化。
2. `message_end` 是普通消息写入 Session 的关键事件，而不是每一个 Token 或 Streaming Delta 都作为一条完整消息写入 Session。

### 第七步：把完整过程串起来：一轮真实执行

假设用户问：

> 分析 model.py，如果模型使用 XGBoost，请解释为什么选择它。

整个链路如下：

```text
            User
             │
             ▼
    AgentSession.prompt()
             │
             ▼
      Input Processing
             │
             ▼
      Compaction Check
             │
             ▼
     Build New Messages
             │
             ▼
      Extension Hook
             │
             ▼
       Agent.prompt()
             │
             ▼
        Agent Loop
             │
             ▼
         LLM Call
             │
             ▼
       Tool Call
             │
             ▼
       read_file()
             │
             ▼
       Tool Result
             │
             ▼
        LLM Call
             │
             ▼
       Final Answer
             │
             ▼
       Agent Events
             │
             ▼
    AgentSession Handler
             │
             ▼
      SessionManager
             │
             ▼
         JSONL
```

Pi 最值得学习的不是 JSONL，而是以下五个设计思想。

| 设计思想 | Pi 的实现 | 架构价值 |
| --- | --- | --- |
| 分层解耦 | Agent / AgentSession / SessionManager | Runtime 不承担全部业务职责 |
| 状态恢复 | `buildSessionContext()` + `replaceMessages()` | 持久化历史可以重建运行时消息 |
| 事件驱动 | `agent.subscribe()` | 执行与持久化解耦 |
| 上下文动态构建 | ResourceLoader + Prompt + Compaction | 不把所有资源都塞进历史消息 |
| 扩展生命周期 | Extension Hooks | 可以介入输入、Prompt、工具和 Session 生命周期 |

Pi 的持久化不等于强一致性执行恢复。企业级系统必须额外考虑：

- Tool Execution ID
- 幂等键
- 执行状态机
- Checkpoint
- 外部副作用确认
- 人工审批与补偿操作

这也是为什么 Session History 和 Workflow Checkpoint 必须分开设计。

## Pi-Tool

Pi 的 Tool 系统采用的是“工具定义 + Agent Runtime 调度 + 工具执行 + 结果回填”的设计。

Pi Coding Agent 默认提供的工具主要围绕代码开发和终端操作设计：

- 文件读取与搜索
- 文件创建和编辑
- Shell 命令执行
- 任务执行过程中的工具状态反馈

- **Built-in Tools**：Pi Coding Agent 自带的工具。
- **Default Enabled Tools**：启动时默认启用的工具。

### 默认启用的 4 个工具

- `read` — 文件读取
- `bash` — Shell 命令执行
- `edit` — 精确文本修改
- `write` — 文件创建和覆盖

### 另外 4 个内置工具

这几个主要用于文件发现和代码搜索。

| Tool | 作用 | 典型场景 |
| --- | --- | --- |
| `grep` | 搜索文件内容 | 搜索某个函数、变量 |
| `find` | 按 Glob 模式查找文件 | 查找所有 Python 文件 |
| `ls` | 列出目录内容 | 浏览项目结构 |
| `powershell` | 执行 Windows PowerShell 命令 | Windows 环境替代 Bash |

### 企业级 Tool Security Pipeline

1. **Authentication**：当前用户是谁？
2. **Authorization**：用户是否有权访问该批次、项目或资源？
3. **Input Validation**：参数是否合法，是否存在 SQL 注入、路径穿越等风险？
4. **Policy Check**：当前操作是否属于高风险操作？
5. **Human Approval**：是否需要人工审批？
6. **Execution**：执行工具并检查结果。
7. **Audit**：记录调用人、参数、执行结果、耗时和关联任务。

还要注意几个具体风险：

- `bash`：命令注入、任意代码执行、文件系统访问。
- `read`：越权读取、路径穿越、敏感文件泄露。
- `write` / `edit`：覆盖重要文件、并发写入冲突。
- 数据库 Tool：越权查询、SQL 注入、大范围数据导出。
- 外部 API Tool：重复提交、幂等性和副作用。

Pi Extension 文档还特别提醒：多个工具可能并行执行。如果自定义工具会修改同一文件，应使用 `withFileMutationQueue()` 参与文件修改队列，避免竞争覆盖。

## Execution Environment

Execution Environment Abstraction 可以把 Agent 的决策逻辑和具体执行基础设施解耦。

## Event Stream

假设有一个 Agent 正在运行：

- UI 想知道 Agent 输出了什么。
- Logger 想知道 Agent 什么时候开始和结束。
- SessionManager 想知道什么时候需要保存消息。
- Extension 想知道什么时候工具执行完成。

### Observer Pattern 的解决方案

让 Agent 只负责发布事件。其他模块自己注册监听器。

![Observer Pattern：Agent 发布事件，订阅者自行监听](../img/agent/pi-observer-pattern.png)

这样，Agent 不需要知道有多少个订阅者，也不需要知道订阅者具体做什么。

Pi Agent 的核心 Event 发布订阅机制，主要是基于内存中的 Listener 集合实现的，不是基于 Middleware，也不是 Redis、Kafka 这类消息队列。

它采用的是一种轻量级的、进程内（In-process）的事件分发模式：

- 发布：Agent 内部产生事件，调用 `processEvents(event)`。
- 注册：通过 `Agent.subscribe(listener)` 注册监听器。
- 存储：使用内存中的 `Set` 保存 Listener。
- 分发：遍历 Listener，依次执行回调。
- 同步：通过 `await` 等待异步 Listener 完成。
- 取消订阅：通过 `unsubscribe()` 从 `Set` 删除监听器。

| 机制 | Pi Agent 是否使用 | 作用 |
| --- | --- | --- |
| Middleware | 不是核心 Event 发布订阅机制 | 在执行流程中拦截、修改或扩展行为 |
| In-memory Event Dispatcher | 是 | 保存订阅者、分发事件 |
| Message Queue | 核心机制不是 | 异步解耦、持久化、跨进程传递 |

Pi 的核心事件机制理解为一个内存中的 Event Dispatcher。

### 1. Pi 的 Event 发布订阅架构

![Agent Event Dispatcher：内存中的事件分发](../img/agent/pi-event-dispatcher.png)

这里的 B、C、D 是说明订阅机制可以支持多个消费者的示意，不代表 Pi 默认一定注册了这些监听器。

### 2. Listener 到底存在哪里？是不是 Agent State？

Listener 存在 Agent 对象的内存属性中，不存在 `AgentState.messages`，也不属于 LLM Context 或 Memory。

```ts
class Agent {
  // Agent 运行状态
  private _state: AgentState;

  // 事件订阅者
  private listeners = new Set<AgentEventListener>();

  subscribe(listener: AgentEventListener) {
    this.listeners.add(listener);

    return () => {
      this.listeners.delete(listener);
    };
  }
}
```

```ts
Agent._state = {
  messages: [],
  streamingMessage: undefined,
  isStreaming: false,
  pendingToolCalls: new Set(),
};
```

`Agent._state` 记录 Agent 当前执行状态和对话上下文。`SessionManager` 把 `session.jsonl` 保存为对话消息及 Session 结构化记录。

| 问题 | 答案 |
| --- | --- |
| Listener 是否在内存？ | 是 |
| Listener 是否在 AgentState？ | 不是 |
| Listener 是否保存到 JSONL？ | 不保存订阅关系 |
| 重启进程后 Listener 是否还在？ | 不在，需要重新注册 |
| Event 是否自动保存？ | 不会，除非业务消费者主动持久化 |
| 是否支持历史 Event Replay？ | 核心 Dispatcher 不提供 |

Pi 的 Event 是内存中的观察者模式（Observer Pattern），而不是一个完整的分布式消息系统。

这套机制实际上涉及四个核心概念：

1. Publisher（发布者）：产生事件的对象。
2. Subscriber（订阅者）：注册自己，希望接收事件的对象。
3. Dispatcher（分发器）：负责把事件交给订阅者。
4. Event（事件）：发布者与订阅者之间传递的数据。

### 3. Pi Event 的技术实现

| 维度 | 实现 |
| --- | --- |
| 设计模式 | Observer Pattern |
| 订阅者存储 | JavaScript Set |
| 事件分发 | `for...of` + `await` |
| 执行模型 | In-process |
| 事件缓冲 | subscribe 路径没有独立队列 |
| 持久化 | 不自动持久化 Event |

Pi 的事件机制是一个轻量级、进程内、基于 Observer Pattern 的 Agent Runtime 事件分发系统。它通过 `AgentEvent` 描述运行状态变化，通过 `subscribe()` 注册监听器，通过 `processEvents()` 更新状态并按顺序通知订阅者，再由 `AgentSession` 将 Runtime 事件桥接到应用层。

它的核心优势是简单、低延迟、易扩展；核心局限是缺少分布式消息系统的持久化、重试和回放能力。

Pi 的事件机制本质上是一个以 Agent Runtime 为核心、基于内存观察者模式（Observer Pattern）的事件分发系统。它负责将 Agent Loop 执行过程中产生的事件，分发给 UI、Session、Extension 和其他业务模块。

核心设计思想是：

```text
Agent Loop 产生事件 → Agent 更新内部状态 → Event Dispatcher 分发事件 → 各个 Listener 响应
```

![Pi Event 整体架构：Agent Loop 产生事件并分发给 Listener](../img/agent/pi-event-architecture.png)

### 4. 核心组成

| 组成 | 核心职责 |
| --- | --- |
| `AgentEvent` | 定义 Agent 运行过程中发生的事件 |
| Agent Loop | 产生事件 |
| `AgentState` | 保存 Agent 当前运行状态 |
| `listeners` | 保存事件订阅者 |
| `subscribe()` | 注册事件监听器 |
| `unsubscribe()` | 取消订阅 |
| `processEvents()` | 更新状态并分发事件 |
| `AgentSession` | 连接 Agent Runtime 与应用层 |
| Extension | 扩展 Agent 生命周期行为 |

#### Listener 注册

Pi 使用 JavaScript `Set` 保存监听器。特点：

- 进程内存管理。
- 函数引用去重。
- 按注册顺序遍历。
- 支持主动取消订阅。
- 订阅关系不持久化。

#### Event 分发

核心逻辑可以抽象为：

```js
async function processEvents(event) {
  // 1. 更新 Agent State
  updateAgentState(event);

  // 2. 通知所有 Listener
  for (const listener of listeners) {
    await listener(event, signal);
  }
}
```

执行顺序：

```text
Event 产生
   ↓
更新 Agent State
   ↓
遍历 Listener
   ↓
Listener A 执行完成
   ↓
Listener B 执行完成
   ↓
Listener C 执行完成
   ↓
继续事件处理流程
```

这里最重要的设计是 `await`：Pi 的 `Agent.subscribe()` 使用串行异步通知，而不是默认并行广播。因此，慢 Listener 可能影响 Agent Loop 的事件推进。

### 5. 两种事件消费模式：Push vs Pull

这是理解 Pi 事件系统最重要的知识点之一。

| 维度 | `Agent.subscribe()` | `agentLoop()` |
| --- | --- | --- |
| 模式 | Push | Pull |
| 实现 | Observer | EventStream |
| 消费方式 | 主动调用 Listener | `for await` 消费 |
| 消费者 | 回调函数 | 异步迭代器 |
| 是否等待异步 Listener | 是 | 不以 Listener 为处理屏障 |
| 典型用途 | Agent 状态通知、Session 集成 | 直接观察 Loop 事件 |

```js
// Push
agent.subscribe(async (event) => {
  await handleEvent(event);
});

// Pull
for await (const event of agentLoop(...)) {
  handleEvent(event);
}
```

### 6. Agent 与 AgentSession 的关系

这是 Pi 事件机制中的另一个关键设计。

```text
          Agent Loop
              |
              ▼
         Agent Core
              |
       Agent.subscribe()
              |
              ▼
      AgentSession 内部监听器
       _handleAgentEvent()
              |
       ┌──────┼────────┐
       ▼      ▼        ▼
   Extension Session  Persistence
     Hooks   Events    JSONL
       |
       ▼
   Application / UI
```

| 维度 | `Agent.subscribe` | `AgentSession.subscribe` |
| --- | --- | --- |
| 所属层 | Agent Core | Session / Application |
| 监听对象 | `AgentEvent` | `SessionEvent` |
| 主要用途 | Runtime 事件分发 | 应用层事件通知 |
| 异步语义 | Listener 可以返回 Promise，分发时 await | 通常为同步回调，不等待异步返回值 |

`_handleAgentEvent()` 是重要的桥接点：负责把底层 Agent 事件转化为 Session 层需要处理的生命周期行为。

### 7. Pi 事件机制的设计特点

| 设计维度 | Pi 的设计 | 带来的影响 |
| --- | --- | --- |
| 事件模型 | Observer Pattern | 实现简单 |
| Listener 容器 | Set | 注册和删除方便 |
| 通信范围 | 进程内 | 不支持天然跨进程通信 |
| 调度方式 | 串行 await | 有序，但可能被慢监听器拖慢 |
| 状态管理 | 先更新 State，再通知 | Listener 能观察到更新后的状态 |
| 生命周期 | subscribe / unsubscribe | 需要管理监听器生命周期 |
| 持久化 | Session 持久化与事件通知分离 | 不等于完整 Event Store |
| 扩展机制 | Session / Extension | 支持应用层扩展 |

### 8. Pi 没有解决什么问题？

理解一个架构，不仅要知道它做了什么，也要知道它没有做什么。

Pi 的 `Agent.subscribe()` 本身不是完整的消息中间件，不直接提供：

- 跨进程事件通信。
- 消息持久化和 ACK。
- 消费者组。
- 自动重试和死信队列。
- 事件 Replay。
- 分布式事件顺序保证。

如果要构建企业级 Agent 平台，可以在 Pi 的基础上增加三层：

1. **Runtime Event Bus（实时事件）**  
   内存 Observer：处理 Token、Tool、Agent State 等事件。
2. **Application Event Bus（异步任务）**  
   Queue / Worker：处理 Memory、Embedding、Workflow 等任务。
3. **Durable Event Store（事件持久化）**  
   数据库 / Event Log：负责审计、追踪、Replay 和故障恢复。

### 9. 最终知识框架

建议把 Pi Event System 记成下面这张知识图：

```text
Pi Event System
│
├── 1. Event Model
│   ├── AgentEvent
│   ├── Event Types
│   └── Event Lifecycle
│
├── 2. Event Producer
│   ├── Agent Loop
│   └── EventStream
│
├── 3. Event Dispatcher
│   ├── subscribe()
│   ├── unsubscribe()
│   ├── listeners: Set
│   └── processEvents()
│
├── 4. Event Consumer
│   ├── UI
│   ├── AgentSession
│   └── Extension
│
├── 5. Execution Semantics
│   ├── Push / Pull
│   ├── Serial await
│   ├── AbortSignal
│   └── Error Handling
│
└── 6. Persistence
    ├── Session Persistence
    ├── Event Log
    └── Event Replay（扩展能力）
```

**一句话总结：**

Pi 的事件机制是一个轻量级、进程内、基于 Observer Pattern 的 Agent Runtime 事件分发系统。它通过 `AgentEvent` 描述运行状态变化，通过 `subscribe()` 注册监听器，通过 `processEvents()` 更新状态并按顺序通知订阅者，再由 `AgentSession` 将 Runtime 事件桥接到应用层。

它的核心优势是简单、低延迟、易扩展；核心局限是缺少分布式消息系统的持久化、重试和回放能力。

## Pi Agent Orchestrator

在 Pi 中，这个协调职责主要由两层承担：

- **Agent**（`packages/agent`）：负责底层 Agent Runtime，包括消息上下文、Agent Loop、Tool 执行、事件和队列。
- **AgentSession**（`packages/coding-agent`）：负责 Coding Agent 产品层的会话协调，包括 Session 管理、Prompt 处理、Extension、资源加载、Compaction 和底层 Agent 的生命周期。

Pi 的 Orchestrator 理解为一个分层协调器，而不是一个单独的 Planner。

![Pi Orchestration Architecture](../img/agent/pi-orchestration-architecture.png)

这个分层有两个重点：

1. `AgentSession` 管理的是一次完整的 Coding Agent 使用体验。
2. `Agent` 管理的是一次或多次 Agent 执行所需的运行时状态。

Pi 的基础模式是 LLM-driven orchestration（模型驱动的编排）。模型根据当前上下文动态决定下一步，而 Agent Runtime 负责执行和控制。

| 对比 | Pi 基础模式 | 传统 Planner + Executor |
| --- | --- | --- |
| 任务规划 | LLM 每轮动态决策 | 独立 Planner 预先规划 |
| 执行路径 | 根据工具结果动态变化 | 根据任务 DAG 执行 |
| Tool 选择 | 模型选择 | Planner 分配 |
| 流程控制 | Agent Loop | Workflow Engine |
| 动态调整 | Steering / Follow-up | 修改任务计划 |
| 适用场景 | 开放式任务、交互式 Agent | 固定流程、可审计业务流程 |

这并不意味着 Pi 不能实现 Planner。你完全可以通过 Extension、Custom Tool 或更上层的应用逻辑，在 Pi Runtime 之上增加 Planner、Workflow 或 Multi-Agent Supervisor。

## 面试题

### Q：为什么不直接在 Agent 中调用 OpenAI API？

因为 Agent Runtime 和模型供应商应该解耦。通过统一的 Model Provider Abstraction，可以支持多模型切换、统一消息格式、流式输出以及不同模型能力的适配。同时，Runtime 不需要关心每个厂商底层 API 的具体差异。

### Q：如果面试官只给你 3 分钟介绍 Pi？

Pi-mono 是一个模块化的 AI Agent 工具链。我认为它最值得学习的地方不是 Coding Agent 的功能，而是它对 Agent Runtime 的抽象。

第一，它将模型调用层与 Agent Runtime 分离，通过统一的 Provider 接口支持多模型。  
第二，Agent Core 使用循环执行机制，将 LLM Reasoning、Tool Calling 和 Observation 连接起来，并通过事件机制暴露执行生命周期。  
第三，Coding Agent 在 Runtime 之上增加 Session、Context Management、Skills 和 Extensions，使 Agent 具备持续工作的能力。  
第四，Pi 通过 Steering、Follow-up、Session Branching 和 Compaction 处理用户干预、任务续接、历史管理和上下文限制。

如果进一步将它扩展到企业环境，我会在 Runtime 之外增加 Workflow Orchestration、RBAC、Sandbox、分布式任务执行、Checkpoint 和 Observability。

### Q：从数据库设计角度看，Pi 为什么不使用 PostgreSQL？

Pi 选择 JSONL，而不是 PostgreSQL、MySQL 或 MongoDB。我认为主要是因为它的目标是一个轻量、可嵌入的本地 Agent Runtime。

#### JSONL vs PostgreSQL

| 对比维度 | Pi JSONL | PostgreSQL |
| --- | --- | --- |
| 存储单位 | 文件 | 数据库记录 |
| 写入 | 追加记录 | INSERT / UPDATE |
| 历史追踪 | 天然追加式 | 需要设计 |
| Tree Branching | `parentId` | 需要关系模型 |
| 恢复 | 读取和解析文件 | 查询数据库 |
| 多用户并发 | 不适合直接共享写入 | 支持 |
| 复杂查询 | 需要额外索引 | SQL |
| 事务 | 没有数据库级事务 | ACID |
| 分布式部署 | 需要额外方案 | 更容易扩展 |

Pi 的 Session 设计实际上解决了三个不同的问题：

1. **Persistence**：如何保存 Agent 的执行过程？
2. **Navigation**：如何在不同历史分支之间切换？
3. **Reconstruction**：如何从历史记录恢复 LLM 所需要的上下文？

### Q：Pi Session 是如何设计的？

Pi 的 Session 采用本地 JSONL 文件作为持久化载体，整体设计可以理解为 Append-only Event Log 加 Tree Structure。每个 Session 对应一个独立 JSONL 文件，每一行存储一条 Entry，包括 User Message、Assistant Message、Tool Call、Tool Result、Model Change 和 Compaction 等。每条 Entry 都有唯一 ID 和 Parent ID，通过 Parent ID 构建树形结构。Pi 使用 Leaf 指向当前活跃分支。恢复 Session 时，从 Leaf 沿 Parent ID 回溯，重建当前分支的消息上下文，并结合 Compaction Entry 恢复压缩后的 Context。Session Manager 提供创建、恢复、追加、分支导航和上下文重建 API。企业级扩展可采用 PostgreSQL + Object Storage + Redis，并增加租户隔离、事务、Checkpoint、分布式锁和审计能力。

### Q：Session 和 Memory 有什么区别？

**推荐回答：**

Session 是完整的交互事件历史，主要解决历史保存、恢复和分支管理。Memory 是从历史中筛选、提炼出的可复用知识，主要解决跨 Session 的信息复用。

Session 可以包含大量临时信息，而 Memory 应该更关注长期价值。

### Q：Session 和 Context 有什么区别？

**推荐回答：**

Session 是持久化的历史数据，Context 是当前模型调用所使用的信息集合。

Context 通常由 Session 的活跃分支、Compaction 结果、System Prompt、工具定义以及其他相关资源共同构建。Context 是 Session 的一种投影，而不是 Session 的完整副本。

### Q：Agent State 能不能直接持久化？

**推荐回答：**

可以，但不能简单地将运行时对象序列化后就认为完成了恢复。

Agent State 包含模型配置、消息、流式状态和待执行工具调用等内容。真正的恢复还需要考虑工具执行是否完成、外部副作用是否已经发生、运行任务是否可以安全重试。

因此需要区分持久化历史、运行时状态和执行 Checkpoint。

### Q：Compaction 和 Memory 有什么区别？

**推荐回答：**

Compaction 是针对当前 Session 的上下文压缩，主要目的是减少 Token 消耗。

Memory 是跨 Session 的知识复用，主要目的是提高 Agent 的长期连续性。

Compaction Summary 不应该未经判断就直接变成长期 Memory。

### Q：如果要给 Pi 增加长期 Memory，你会怎么设计？

**推荐回答：**

我会在 Session 和 Context Builder 之间增加 Memory Service。

1. 在任务结束或关键事件发生时，提取候选 Memory。
2. 识别用户偏好、项目事实、任务经验和流程知识。
3. 保存 Memory 的来源、时间、置信度、权限和版本。
4. 新 Session 开始时，根据用户、项目和当前任务检索相关 Memory。
5. 将检索结果经过权限过滤和 Token Budget 控制后注入 Context。
6. 通过反馈、冲突检测和过期策略持续维护 Memory。

### Q：如何回答 Pi 的 Tool 架构？

可以直接使用下面这段回答：

**面试回答参考**

Pi 的 Tool 系统采用统一的 `AgentTool` 抽象，将工具定义与实际执行解耦。一个 Tool 包含 `name`、`description`、`parameters`、`execute` 等核心字段。参数使用 Schema 描述，既用于向 LLM 暴露工具定义，也用于 Runtime 参数验证。

在执行阶段，Agent Loop 根据模型返回的 Tool Call 找到对应工具，完成参数预处理和校验，然后执行工具，并将 Tool Result 重新加入消息历史，继续下一轮模型推理。

在扩展性方面，Pi 支持 Built-in Tools、Extension Tools 和 SDK Custom Tools。工具还支持并行或串行执行、AbortSignal、执行过程更新，以及自定义 UI 渲染。

如果用于企业场景，我会在 Tool Execution 层增加 RBAC、Policy Engine、Human Approval、Audit Log 和幂等控制，并通过 Tool Search 或类似机制实现工具按需发现，避免将大量工具定义全部暴露给 LLM。

最后一个关键问题值得继续研究：Pi 的 Tool、MCP Server、Skill 三者到底有什么区别？

这是 Agent 面试中很容易混淆的三个概念：

- **Tool** 是可执行的能力接口。
- **MCP** 是跨进程、跨系统暴露工具和资源的协议。
- **Skill** 是告诉 Agent 如何完成某类任务的知识与操作指南。

### Q：Context Window 满了怎么办？

**推荐回答：**

首先监控模型的 Token 使用量，提前预留输出和工具调用空间。当接近限制时触发 Compaction，对较早的交互记录进行摘要，保留近期消息以及关键任务状态。如果发生 Context Overflow，则需要进行恢复和重试。同时，原始 Session 记录应该保留，避免摘要过程丢失可追溯性。

### Q：Pi 的架构有什么优缺点？

#### 1. 优势

| 设计 | 优势 |
| --- | --- |
| Minimal Agent Core | 核心逻辑简单，容易理解和扩展 |
| Model Abstraction | 支持不同模型 Provider |
| Tool-based Architecture | 能力可以通过工具扩展 |
| Event-driven | UI 和 Runtime 解耦 |
| Session Tree | 支持历史回溯和分支 |
| Extensions | 能够高度定制 |
| Skills | 降低专业知识加载成本 |

#### 2. 局限性和企业级改造方向

- **单 Agent Loop 不等于复杂 Workflow**  
  Pi 的基础 Loop 擅长动态工具调用，但涉及审批、长时间任务、跨 Agent 协作时，需要额外的编排层。  
  改进：引入 Workflow Engine、状态持久化和任务调度。
- **Context Compaction 存在信息损失**  
  摘要不能保证所有重要信息都保留。  
  改进：结构化 Task State + Memory + RAG + 原始 Session。
- **本地插件安全边界不等于企业安全边界**  
  Extension 可以执行任意代码，不能直接把可信任本地环境的安全模型用于多租户 SaaS。  
  改进：Sandbox、RBAC、Tool Permission、租户隔离。
- **长任务需要更可靠的恢复机制**  
  单纯保存对话记录，并不等于能从任意工具执行中断点安全恢复。  
  改进：Checkpoint、任务状态机、幂等 Tool、重试策略。
- **缺少完整的企业级可观测性体系**  
  需要关注 Token、成本、延迟、工具失败率和模型质量。  
  改进：OpenTelemetry、Tracing、Metrics、Evaluation。

Pi 的 Session 持久化主要解决历史记录和恢复工作上下文的问题；企业级 Workflow Checkpoint 则还需要保证业务步骤、外部副作用和执行状态的一致性。

### Q：为什么选择 Pi，而不是 LangGraph？

如果我要构建一个轻量、可扩展的 Coding Agent，Pi 的 Agent Runtime 和 Harness 设计非常值得借鉴。它把模型抽象、工具执行、消息状态和会话管理做了比较清晰的分层。

如果任务涉及复杂的业务状态流转，例如审批、人工确认、长时间运行和多个分支，我更倾向于使用 LangGraph 或在 Pi Runtime 外面增加 Workflow Engine。

我不会认为这两个方案互相替代。它们解决的是不同层次的问题。

#### 核心维度对比

| 维度 | Pi | LangGraph | CrewAI |
| --- | --- | --- | --- |
| 核心抽象 | Agent Loop | Graph | Crew / Task |
| 流程控制 | LLM 驱动 | 显式节点和边 | Agent / Process |
| 工具执行 | Tool Calling | Tool / Node | Tool |
| 多 Agent | 可扩展实现 | 支持 | 核心能力 |
| 状态管理 | Agent State / Session | Graph State | Task / Crew State |
| 人工干预 | 消息队列 / Extensions | Interrupt | Human Input |
| 持久化 | Session | Checkpointer | 依具体实现 |
| 典型用途 | Coding Agent | 复杂 Agent Workflow | 角色协作任务 |

### Q：Pi 如何扩展成企业级 Agent Platform？

增加租户隔离、身份权限、Workflow Engine、任务队列、分布式执行、Checkpoint、审计和可观测性。

### Q：Pi 如何支持多个 Agent 协作？

增加 Supervisor 或 Orchestrator，定义 Agent 间的任务契约、消息协议、共享状态、结果验证和失败处理。

### Q：面试时怎么总结 Pi Orchestrator？

可以用下面这段回答：

Pi 并没有独立的 `AgentOrchestrator` 类，它采用分层协调设计。上层 `AgentSession` 负责 Prompt 生命周期、Session 管理、模型配置、资源加载、Extension、Compaction 和 Retry；底层 `Agent` 负责 Agent State、消息管理、Tool Registry、Queue、Abort 和 Agent Loop。

`AgentSession` 通过订阅 Agent Events 与底层 Runtime 解耦。用户输入经过 Prompt Pipeline 预处理后，进入 Agent Runtime。Runtime 再通过 Agent Loop 驱动 LLM 和 Tool 交替执行，最终由事件机制将执行状态反馈给 Session、UI 和 Extension。

这是一种以 Agent Runtime 为核心、以事件驱动为纽带的分层架构，而不是一个必须先生成完整任务 DAG 的传统 Workflow Orchestrator。

## Reference

[1] [https://pistudy.com.cn/questions/](https://pistudy.com.cn/questions/)
