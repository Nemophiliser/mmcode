# MMCode 整体设计文档

## 一、系统背景与核心挑战

### 1. LLM Coding Agent 的真实编程瓶颈

2025 至 2026 年，以 Claude Code、Cursor、Aider、Copilot 为代表的大模型编程智能体（Coding Agent）已成为软件工程领域的核心生产力工具。基于 Anthropic 主导的 **Model Context Protocol (MCP)**，Agent 得以统一接入文件系统、Shell、Git、数据库、浏览器等异构外部能力，实现了从"代码补全"到"自主规划—工具调用—结果评估"的质变跨越。

然而，在真实编程任务的长程闭环中，Coding Agent 面临五大结构性瓶颈：

- **上下文窗口有限且易膨胀**：单次会话写入数十个文件、执行上百条 Shell 命令、读取大量源码后，即使 200K 的上下文窗口也会快速触顶。简单截断策略会丢弃关键系统提示词与历史决策，导致 Agent 在 2-3 小时后进入"失忆"状态。
- **MCP 工具定义占用大量 Token**：用户常配 5 个 MCP Server、60+ 个工具。每个工具的完整 schema 包含名字、描述、参数定义，全塞进去接近 **11,000 tokens**，200K 窗口还没开始干活就吃掉 5.5%；每轮请求重复渲染 tools 数组还会导致 Anthropic prefix cache 频繁失效（命中率从 99.4% 跌至 9.5%），历史越长重算代价越高。
- **跨会话记忆易丢失**：用户项目规范、个人编码偏好、历史决策理由等关键"隐式知识"无法在 Agent 重启后自动恢复。每次新会话都要重新"说教"一遍，体验割裂。
- **权限审批频繁导致疲劳**：每一次写文件、执行 Shell 命令都弹权限确认，单次会话平均 **30+ 次弹窗**，用户被迫在"繁琐安全"与"放任自流"之间反复切换。
- **单 Agent 难以完成跨文件重构**：涉及多文件联动修改的大型重构任务，单 Agent 上下文被 20 个文件内容撑爆后，容易丢失全局一致性，改错文件、漏改引用。

### 2. 设计目标与理念

针对上述挑战，**MMCode** 确立了四项核心工程设计理念：

1. **轻量高效优先**：在 200K 上下文预算内，通过延迟加载、按需展开、缓存锚定等策略，将非必要 Token 开销降至最低，让窗口主要服务于编程任务本身。
2. **全闭环上下文保护**：构建"软触发熔断—硬触发强压—结构化恢复"的三层上下文保护机制，确保 8 小时以上连续编程不丢失关键决策链。
3. **人机协同而非人机对立**：设计四态权限矩阵（默认/接受编辑/计划/绕过），让用户在不同阶段选择不同信任级别，将弹窗频率从 30 次降至 5 次以内。
4. **分层解耦架构**：五层核心层 + 独立协作层的模块化体系，支撑多模型无缝接入、MCP 工具生态扩展与多 Agent 并行协作。

### 3. 核心成果指标

| 维度 | 指标 | 基准对比 | 技术手段 |
|------|------|----------|----------|
| MCP Token 效率 | 工具描述 Token 占用**减少 85%** | 全量加载 11K → 分发模式 ~1.7K tokens | 三模式加载策略（eager/native/dispatch）+ ToolSearch 按需展开 + mcp_call 统一入口 |
| 长会话能力 | 支持 **8 小时以上** 连续编程不丢失关键上下文 | 传统截断策略 2-3 小时进入失忆 | 软硬双阈值熔断 + RecoveryState 结构化恢复 |
| 权限疲劳 | 单次会话权限弹窗从 **30 次降至 5 次以内** | 每写/每命令必弹窗 | 四态权限矩阵 + 安全命令白名单 + 规则引擎 |
| 上下文保留率 | 关键信息保留率从 **17% 提升至 100%** | 简单截断策略仅能保留尾部片段 | 摘要 + 恢复块（最近文件/激活技能/工具列表）+ 尾部原文三重保留 |
| 跨文件重构 | 多 Agent 协作相较单 Agent **耗时降低约 60%** | 单 Agent 上下文爆炸后串行迭代 | Coordinator 模式 + Git worktree 隔离 + Mailbox 消息投递 |

---

## 二、系统分层架构设计

MMCode 采用**五层核心层 + 独立协作层**的解耦模块化设计体系，由内至外划分为六大层次：

```mermaid
flowchart TD
    subgraph Layer1["L1 引擎层 (Engine Layer)"]
        AGENT["Agent (ReAct 主循环)"]
        CONV["ConversationManager<br/>(对话历史管理)"]
        CLIENT["LLMClient<br/>(多模型 ABC 抽象)"]
    end

    subgraph Layer2["L2 工具层 (Tools Layer)"]
        BUILTIN["内置工具集<br/>(ReadFile/EditFile/Bash/Grep ...)"]
        MCP["MCP 工具扩展<br/>(MCPToolWrapper + 三模式加载)"]
        SKILLS["Skills 技能<br/>(项目级/用户级/内置三级)"]
        REG["ToolRegistry + tool_filter<br/>(精细化工具集裁剪)"]
    end

    subgraph Layer3["L3 交互层 (Interaction Layer)"]
        TUI["Textual TUI<br/>(NoAltScreenDriver 滚动回看)"]
        PERM_DIALOG["PermissionDialog<br/>(权限确认弹窗)"]
        PLAN_DIALOG["PlanDialog<br/>(计划模式交互)"]
    end

    subgraph Layer4["L4 安全层 (Security Layer)"]
        PERM_CHECK["PermissionChecker<br/>(四态矩阵 + 三层判定)"]
        DANGER["DangerousCommandDetector<br/>(危险命令黑名单)"]
        SANDBOX["PathSandbox<br/>(路径边界 + 禁写保护)"]
        RULE["RuleEngine<br/>(YAML 规则文件)"]
        HOOK["HookEngine<br/>(全链路事件钩子)"]
    end

    subgraph Layer5["L5 记忆层 (Memory Layer)"]
        AUTO["MemoryManager<br/>(auto_memory .md + MEMORY.md 索引)"]
        RECALL["MemoryRecall<br/>(LLM 选择器召回)"]
        CONSOL["MemoryConsolidator<br/>(跨会话提取合并)"]
    end

    subgraph Layer6["独立层：跨 Agent 协作层 (Team Layer)"]
        TM["TeamManager<br/>(团队生命周期)"]
        MB["Mailbox<br/>(Agent 间消息投递)"]
        BD["BackendDetection<br/>(tmux/iterm2/InProcess)"]
        WT["Git Worktree<br/>(每团队独立隔离)"]
        COORD["Coordinator 模式<br/>(Lead 纯调度 + Worker 执行)"]
    end

    Layer1 --> Layer2
    Layer1 --> Layer4
    Layer1 --> Layer5
    Layer1 --> Layer6
    Layer2 --> Layer1
    Layer3 --> Layer1
    Layer3 --> Layer4
    Layer4 --> Layer1
    Layer5 --> Layer1
    Layer6 --> Layer1
```

### 核心模块职责说明

- **L1 引擎层**：承载 ReAct 主循环的核心调度。`Agent.run()` 是整个系统的心脏——每一轮迭代依次执行：消费 Mailbox 消息 → 注入 system prompt → 公告延迟工具 → 自动压缩检查 → LLM 流式调用 → 收集 tool_calls → 分批并发执行 → 权限检查 → 结果入历史。`LLMClient` 通过 ABC 抽象屏蔽了 Anthropic / OpenAI / OpenAI 兼容端点的协议差异，并内置 `cache_control` 锚定机制利用 Anthropic prefix caching 将重复请求费用降至 10%。
- **L2 工具层**：向 LLM 暴露可调用能力。内置 25+ 原生工具覆盖文件读写、Shell 执行、代码搜索、Git 操作；MCP 扩展通过 `MCPToolWrapper` 将外部 Server 工具包装成统一接口，配合 `McpLoadingMode` 的三模式策略实现按需加载；Skills 技能以 `.md` / `skill.yaml` + `prompt.md` 双格式组织，按项目级 → 用户级 → 内置三级优先级加载，激活后注入 system prompt 指引。
- **L3 交互层**：基于 Textual 框架的 TUI 渲染核心。`NoAltScreenDriver` 跳过备用屏切换，让输出保留在主终端 scrollback 区域，方便用户向上翻阅完整交互历史；权限弹窗、计划模式对话框、会话恢复界面等均为异步流式事件消费。
- **L4 安全层**：四态权限矩阵 + 三层判定管道。`PermissionMode` 定义 DEFAULT / ACCEPT_EDITS / PLAN / BYPASS 四种信任级别，与工具类别（read / write / command）组合成 4×3 决策矩阵；判定顺序为：`DangerousCommandDetector`（正则黑名单 → 直接 deny）→ `PathSandbox`（路径边界 + 禁写保护 → 越界 deny）→ `RuleEngine`（YAML 规则文件 → 精细 allow/deny）→ 模式矩阵（默认决策 ask/allow）。`HookEngine` 支持 session_start / turn_start / pre_send / pre_tool（唯一可阻断入口）/ tool_result / file_edit / session_end 等事件钩子点，`find_matching_hooks()` 按事件名 → once/should_run → 条件表达式求值三层过滤，`async_exec` 标记的 Hook 用 `asyncio.ensure_future` 扔后台不阻塞主流程；prompt 类型 Hook 的输出收集到独立队列注入 system prompt，action 类型 Hook 的执行错误仅记日志不中断（Hook 是辅助机制，格式化失败代码还在）。
- **L5 记忆层**：两级存储 + LLM 智能召回。四条记忆类型（user / feedback / project / reference）分别路由到用户级（`~/.mmcode/memory/`）和项目级（`<root>/.mmcode/memory/`），每条记忆为独立 `.md` 文件配 YAML frontmatter，`MEMORY.md` 作为索引入口。召回时以"用户 query + 可用记忆列表"为输入，由 LLM 选择器挑选 Top 5 相关记忆注入 system reminder；`MemoryConsolidator` 在会话尾部自动从对话中提取可沉淀的长期知识。
- **跨 Agent 协作层**：独立于五层核心架构，按需激活。`TeamManager` 负责团队的创建/解散与后台检测（tmux / iTerm2 / 进程内）；`Mailbox` 实现 Agent 间异步消息投递（`<team-notification>` 格式包装）；`Coordinator` 模式将 Lead Agent 的工具集收窄到纯调度（Agent / SendMessage / TaskStop / SyntheticOutput / TeamDelete），强制避免 Lead 因直接读写文件而"抢活"，让其上下文专注于任务分解与状态跟踪；每个团队分配独立 Git worktree 隔离修改，互不污染主仓库。

---

## 三、五大核心能力技术实现

### 1. 能力 1：ReAct 驱动的多轮自主决策引擎

MMCode 的 Agent 主循环是一套完整的 **Thought → Action → Observation** ReAct 实现，支持流式响应、批次并发、权限熔断、钩子注入等能力的无缝交织。

#### 主循环执行流程

```mermaid
flowchart TD
    START(["每轮迭代开始"]) --> HOOK_START["Hook(session_start / turn_start)"]
    HOOK_START --> MAIL["消费 Mailbox 消息<br/>+ 用户通知注入"]
    MAIL --> PROMPT["构建 system prompt<br/>(环境上下文 + 长期记忆 + Hook prompt)"]
    PROMPT --> COORD_CHECK{Coordinator<br/>模式?}
    COORD_CHECK -- 是 --> COORD_INJECT["注入调度指引 reminder<br/>(工具集已收窄)"]
    COORD_CHECK -- 否 --> DEFER["公告延迟工具清单<br/>(ToolSearch + mcp_call 入口)"]
    COORD_INJECT --> DEFER
    DEFER --> COMPACT{"auto_compact<br/>检查"}
    COMPACT -- 软阈值触发 --> CB{"熔断保护<br/>ok?"}
    CB -- 是 --> COMPACT_DO["执行压缩 + 恢复块重建"]
    CB -- 否 / 硬阈值 --> COMPACT_FORCE["强制压缩 (绕过熔断)"]
    COMPACT_DO --> LLM
    COMPACT_FORCE --> LLM
    COMPACT -- 未触发 --> LLM["LLM 流式调用"]
    LLM --> STREAM["StreamCollector<br/>收集 TextDelta / ToolCallDelta"]
    STREAM --> STREAM_EXEC{"收到完整<br/>tool_call?"}
    STREAM_EXEC -- 是 --> EXEC_BATCH{"并发安全<br/>检查"}
    EXEC_BATCH -- 只读工具 --> CONCUR["并发执行<br/>(asyncio.gather)"]
    EXEC_BATCH -- 写/命令 --> SERIAL["串行执行"]
    CONCUR --> PERM
    SERIAL --> PERM["权限检查<br/>(PermissionChecker)"]
    PERM -- ask --> DIALOG["异步弹窗<br/>PermissionDialog"]
    PERM -- allow/deny --> PRETOOL["Hook(pre_tool)<br/>唯一可阻断入口"]
    DIALOG --> PRETOOL
    PRETOOL -- reject --> BLOCK0["抛 ToolRejectedError"]
    PRETOOL -- pass --> EXEC["执行工具"]
    EXEC --> SPILL{"结果落盘检查<br/>> 50K / 200K ?"}
    SPILL -- 是 --> DISK["落盘到会话目录<br/>历史留 2K 预览 + 路径"]
    SPILL -- 否 --> HIST["结果入历史"]
    DISK --> HIST
    HIST --> HOOK_END["Hook(tool_result)"]
    HOOK_END --> DONE{LLM stop?}
    DONE -- 否 --> START
    DONE -- 是 --> END(["会话结束"])
```

#### 关键设计决策

**批次并发判定**：连续的只读工具调用（如 ReadFile + Grep + Glob）合并为一个并发批次用 `asyncio.gather` 同时执行；写操作（WriteFile / EditFile）和 Shell 命令各自独占串行批次。安不安全按**实际参数**判定——`ls` 和 `rm -rf /` 同为 Bash，前者可并发后者必须独占，避免因并发破坏执行顺序。

**流式收齐后批量执行**：不在 ToolCallDelta 到达时立刻调用工具，而是等 StreamEnd 收齐整轮 tool_calls 后再分批。这确保了同一轮内模型给出的执行顺序不会被并发打乱，也避免了 Stream 中途异常导致部分工具执行、部分未执行的状态不一致。

**LLM 缓存锚定优化**：调用 Anthropic 端点时，在 messages 列表最后一条 user 消息的最后一个 block 上附加 `cache_control: ephemeral`，在 tools 列表最后一个**非延迟**工具上同样附加。这样后续请求只要前缀逐字节相同，缓存命中 token 只需支付 **10%** 的费用。刻意选择非延迟工具作为 tools 数组的锚点，是因为带 `defer_loading` 的 MCP 工具与 cache_control 互斥，官方端点会直接拒绝请求。

### 2. 能力 2：MCP 工具三模式延迟加载策略

MCP 工具 schema 的字符密度高、JSON 符号冗余多。MMCode 设计了基于 **schema 体量 + 端点能力** 的动态三模式选择机制，在 tool_filter 精细化裁剪的基础上进一步实现 Token 开销的数量级压缩。

#### 三模式决策树

```mermaid
flowchart TD
    START["会话启动，MCP Server 全部连接完成"] --> MEASURE["measure_mcp_schema_chars()<br/>统计所有 MCP 工具 JSON schema 字符总数"]
    MEASURE --> BUDGET{"估算 token 数<br/>< context_window × 10% ?"}
    BUDGET -- 是 --> EAGER["模式: EAGER<br/>全量进 tools[]<br/>expose_tool_search=false<br/>expose_mcp_call=false"]
    BUDGET -- 否 --> ENDPOINT{"base_url 指向<br/>api.anthropic.com ?"}
    ENDPOINT -- 是 --> NATIVE["模式: NATIVE<br/>带 defer_loading 标记<br/>官方端点服务端隐藏 schema<br/>ToolSearch 回 tool_reference 展开"]
    ENDPOINT -- 否 --> DISPATCH["模式: DISPATCH<br/>MCP 工具完全不进 tools[]<br/>走 mcp_call 统一入口<br/>ToolSearch 按需展开 schema"]
```

#### 效果量化

以作者日常工作配置为例：连接 5 个 MCP Server，共 60+ 个工具。

| 模式 | MCP schema 估算 Token | 200K 窗口占比 | 缓存稳定性 | 额外开销 |
|------|----------------------|---------------|-----------|----------|
| **全量加载**（原始） | ~11,000 | 5.5% | ❌ 每轮渲染 tools[]，prefix cache 每轮重算 | 无 |
| **EAGER** | ~11,000 | 5.5% | ✅ tools[] 稳定不变 | 适合：schema 总量 < 窗口 10% |
| **NATIVE**（Anthropic 官方） | ~1,700 | 0.85% | ✅ tools[] 里放带 `defer_loading` 标记的工具，字节从头到尾不变 | 需 ToolSearch 取 schema，多一跳 |
| **DISPATCH**（兼容端点） | ~1,700 | 0.85% | ✅ MCP 工具完全不进 tools[]，schema 追加在对话末尾 | 需 ToolSearch 取 schema，调用走 mcp_call 统一入口 |

**节省来源拆解（NATIVE / DISPATCH vs 全量加载）：**
1. **延迟加载核心**：system-reminder 里只列一遍工具名字清单（不进 tools[]），模型按需调 ToolSearch 捞 schema，只把本轮实际用到的 4-5 个工具 schema 拉进上下文。常驻入口（ToolSearch + mcp_call）本身是内建工具，schema 极小
2. **缓存零抖动**：NATIVE 模式下 tools[] 数组从头到尾字节不变（MCP 工具带 `defer_loading` 标记，官方端点服务端决定给不给模型看）；DISPATCH 模式下 MCP 工具彻底不进数组，ToolSearch 捞出的 schema 作为文本追加在对话末尾，不动前面的内容——**两种模式都避免了"工具数组一变，后面整段历史缓存全断"的灾难**
3. **缓存代价实测**：20,000 token 历史下，往 tools 末尾加一个工具的缓存命中率从 99.4% 直接跌到 9.5%。历史越长这次重算越贵，因为 prefix cache 是逐字节精确匹配的

**为什么不是所有场景都延迟**：当工具本来就不多、schema 总量占不到窗口 10% 时，直接全量给模型。为了省那点上下文承担 ToolSearch 多一跳 + 参数少了一层 schema 约束，不值。这个阈值参照 Claude Code 的做法设为 10%。

### 3. 能力 3：两层上下文保护 — 落盘 + 摘要压缩

当对话历史接近 context window 上限时，MMCode 不会简单截断尾部（会丢失关键系统提示词与决策链），而是按**代价从小到大、触发时机由早到晚**分两层保护，配合熔断机制确保 8 小时+ 连续会话不丢关键信息。

#### 第一层：工具结果落盘（零信息损失，最轻代价）

每次工具结果产出时立即检查，**在结果入历史之前**拦截大结果：

```mermaid
flowchart LR
    RESULT["工具执行完成<br/>ToolResult(output)"] --> CHECK{"检查 output 大小"}
    CHECK -- 单结果 > 50K 字符 --> SPILL_OUT["落盘到会话目录文件<br/>session_dir / tool-results / {hash}.txt"]
    CHECK -- 本轮结果总和 > 200K 字符 --> SPILL_OUT
    CHECK -- 都不超 --> KEEP(["正常入历史"])
    SPILL_OUT --> TRUNCATE["历史里只留 2K 预览 + 文件路径<br/>'内容已落盘: <path>，共 {N} 字符'"]
```

落盘的关键优势：**不调 LLM、不丢信息、原始数据还在磁盘上可回溯**。代价极小，仅一次文件写入。`is_spill_readback()` 检查工具调用路径指向落盘文件时自动读取原文，保证模型在确实需要时能拿到完整内容。

#### 第二层：自动摘要压缩（LLM 驱动，中等代价）

落盘顶不住的时候（多轮累积后即使每个结果都落盘，对话历史本身还是会膨胀），靠自动压缩扛。

**阈值计算**：参照 Claude Code 的安全边际设计。从 context window 里先扣掉 20K 的压缩输出预留（根据实际 p99.99 数据算的安全边际），再扣 13K 给当前轮次留余量。

以 200K 窗口为例：`200K − 20K（压缩预留）− 13K（当前轮余量）= 167K`，即约 **83.5%** 处触发。

```mermaid
flowchart LR
    T1["每轮 Loop 开始前<br/>auto_compact() 检查"] --> TOK["估算上轮 input_tokens"]
    TOK --> TRIGGER{"上轮 tokens 超过<br/>context_window − 33K ?"}
    TRIGGER -- 否 --> SKIP(["跳过"])
    TRIGGER -- 是 --> CB{"CompactCircuitBreaker<br/>冷却期已过 ?"}
    CB -- 是 --> DO["执行摘要压缩"]
    CB -- 否 --> HARD{"超过<br/>context_window − 16K ?"}
    HARD -- 是 --> FORCE["强制压缩 (绕过熔断)"]
    HARD -- 否 --> SKIP
```

- **CompactCircuitBreaker**：避免连续多轮压缩造成抖动。一次压缩后进入冷却期，冷却期内即使再次触阈值也只在更紧的触发线上才强制压缩
- **用户主动 compact**：逻辑与自动压缩相同，但安全余量更小（用户知道自己在做什么），不算独立的一层

#### 压缩后历史结构

```
┌──────────────────────────────────────────────────────────────┐
│ User Message (压缩后替代原前缀历史)                               │
│   ├── 1. 摘要段落 (LLM 生成, 结构化分节)                          │
│   │     ├── 用户原始任务描述 (必须原样保留, 不许改写)               │
│   │     ├── 文件变更记录                                         │
│   │     ├── 报错信息与修复方案                                   │
│   │     └── 已做出的决策                                         │
│   ├── 2. 恢复块：最近读过的文件 (<= 5 个, 每个 <= 5000 tokens)    │
│   ├── 3. 恢复块：已激活的技能 (总预算 <= 25000 tokens)             │
│   ├── 4. 恢复块：当前可用工具列表                                 │
│   ├── 5. 会话记录文件路径 (供模型查阅完整原始历史)                 │
│   └── 6. 提示段落："内容已截断，不要根据摘要猜测代码细节"          │
├──────────────────────────────────────────────────────────────┤
│ 尾部原文 (KEEP_RECENT_TOKENS ≈ 10,000 tokens 起 / >= 5 条消息)   │
│   ├── 原始 assistant tool_use                                   │
│   ├── 原始 user tool_result                                     │
│   └── ... 保留完整的近期多轮交互                                  │
└──────────────────────────────────────────────────────────────┘
```

**恢复块与尾部原文的区别**：恢复块是压缩前的**关键上下文快照重新附加回来**（读过重的文件、激活过的 Skill、可调用的工具），是"回填"；尾部原文是**近期对话的原始内容**，保证模型能看到最新的多轮交互。二者互补。

**RecoveryState 的并发安全**：用 `threading.Lock()` 保护，文件按 path 去重只保留最新快照，Skill 按 name 去重。压缩触发时消费一次，`replace_history` 替换历史同时清零 `baseline_tokens`、`anchor_count`、`last_input_tokens`（旧锚点对应压缩前的消息列表，已无意义）。

#### 信息保留率 17% → 100% 的根因与修复

| 版本 | 摘要 prompt 设计 | 保留率 | 根因 |
|------|-----------------|--------|------|
| V1（改前） | 自由生成，只说"总结一下之前的对话" | **17%** | 模型自己判断重要性，把"用户最初提的约束条件"当成早期信息压掉了，几千行工具输出反而留着 |
| V2（改后） | 固定分节 + **用户原始任务描述必须原样保留不许改写** | **100%** | 结构化约束让摘要 prompt 强制覆盖四类关键信息 |

构造了一组跨文件重构、排查线上 bug、加新功能的长任务测试集，每个任务跑到压缩触发后，将压缩前的关键信息逐条与摘要对比。V1 改前用户最初的约束条件最常丢失，V2 改后全部 100% 保留。（注：这是构造测试集上的结果，实际业务场景保留率会因任务复杂度和对话长度波动，但结构化约束的有效性已验证。）

### 4. 能力 4：跨会话记忆系统

将 Coding Agent 的"工作记忆"从一次性的对话历史中解放出来，通过两级存储 + LLM 智能召回实现跨会话持久化。

#### 记忆类型与路由

```mermaid
flowchart TD
    SRC["记忆来源<br/>(会话中自动提取 / 用户手动写入)"]
    SRC --> TYPES{"记忆类型"}
    TYPES -- user / feedback --> USER_LEVEL["用户级存储<br/>~/.mmcode/memory/<br/>跟随用户跨项目"]
    TYPES -- project / reference --> PROJ_LEVEL["项目级存储<br/><project_root>/.mmcode/memory/<br/>绑定具体项目"]
    USER_LEVEL --> FILES["独立 .md 文件 + YAML frontmatter<br/><br/>---<br/>type: user<br/>description: '喜欢 4 空格缩进'<br/>---<br/>偏好 4 空格缩进..."]
    PROJ_LEVEL --> FILES
    FILES --> INDEX["MEMORY.md 索引文件<br/>(截断限制 200 行 / 25KB)"]
```

- **frontmatter 结构**：每条记忆的 `.md` 文件头部用 YAML 元数据声明 `type`（四种之一）和 `description`（一句话摘要），供召回选择器快速筛选
- **MEMORY.md 索引**：以 Markdown 表格列出所有记忆文件的文件名、类型和描述，限制 200 行 / 25KB 防止索引本身膨胀
- **去重注入**：`surfaced_memory_paths` 集合记录本会话已注入的记忆路径，避免同一条记忆每轮重复占用选择器名额和上下文窗口

#### 召回执行流程

```mermaid
flowchart LR
    USER["用户发起新请求"] --> RECALL["非阻塞预取<br/>memory_recall_task"]
    RECALL --> SIDE_QUERY["向 LLM 发起 side query<br/>prompt: SELECTOR_SYSTEM_PROMPT"]
    SIDE_QUERY --> SELECTOR["输入: user query + 可用记忆列表 (文件名+描述)<br/>输出: selected_memories: string[]"]
    SELECTOR --> TOP5{"<= 5 条有效记忆 ?"}
    TOP5 -- 是 --> INJECT["注入为 system-reminder<br/>内容: 选中的记忆文件全文"]
    TOP5 -- 否 --> FILTER["预过滤已注入的<br/>surfaced_memory_paths"]
```

**LLM 选择器策略**：明确指示选择器"不要选最近工具的用法说明类记忆——正在用的东西不需要说明书，但坑和警告仍然要选出来"。这避免了工具文档类记忆挤占窗口，同时确保 `tools.MAX_OUTPUT_CHARS`、`sandbox` 边界等"踩过的坑"能被及时召回。

### 5. 能力 5：四态权限管控体系

将"弹窗疲劳"转化为"分级信任"——四态权限矩阵让用户在任务的不同阶段选择合适的安全级别，配合三层判定管道在确认放行之前已经排除了高危场景。

#### 四态 × 工具类别决策矩阵

| 权限模式 | read 工具 | write 工具 | command 工具 | 典型使用场景 |
|----------|:---------:|:----------:|:------------:|-------------|
| **DEFAULT**（默认） | allow | **ask** | **ask** | 日常安全编程，写文件和 Shell 需要确认 |
| **ACCEPT_EDITS** | allow | allow | **ask** | 已明确授权 Agent 修改代码的阶段 |
| **PLAN**（计划模式） | allow | **ask** | **ask** | 任务规划，只允许 Agent/ToolSearch/AskUserQuestion/ExitPlanMode 四种工具 |
| **BYPASS**（完全绕过） | allow | allow | allow | 短时间完全信任，适合一次性批量操作 |

#### 三层判定管道

```mermaid
flowchart TD
    TC["工具调用到达<br/>tool_name + arguments"]
    TC --> L0["L0: Plan 模式例外<br/>→ 白名单检查"]
    L0 --> L1["L1: DangerousCommandDetector<br/>黑名单正则匹配<br/>rm -rf /, mkfs., curl|sh, fork bomb..."]
    L1 -- 命中 --> DENY0["deny + 自动反馈给模型"]
    L1 -- 未命中 --> L2["L2: PathSandbox<br/>路径越界检查 + 禁写保护"]
    L2 -- 越界/禁写 --> DENY1["deny + 原因说明"]
    L2 -- 通过 --> L3["L3: RuleEngine<br/>用户自定义 YAML 规则"]
    L3 -- 命中 --> DECIDE["规则 allow/deny"]
    L3 -- 未命中 --> L4["L4: PermissionMode 矩阵<br/>按模式 × 工具类别查决策"]
    L4 --> DECIDE
    DECIDE -- allow --> ALLOW(["直接放行"])
    DECIDE -- ask --> DIALOG(["异步弹窗<br/>PermissionDialog"])
    DECIDE -- deny --> BLOCK(["强制阻断"])
```

**Plan 模式例外**：在 PLAN 模式下，即使是 DEFAULT 矩阵也不适用——Agent 仅能调用 `Agent`（派发子 Agent 读代码）、`ToolSearch`（读 MCP schema）、`AskUserQuestion`（问用户）、`ExitPlanMode`（退出）。禁止任何实际写操作或命令执行，强制 Agent 先产出计划再动手。

**安全命令白名单**：`_SAFE_COMMANDS` 集合包含 `ls`、`cat`、`git status`、`python --version` 等 50+ 条只读或无副作用命令。`is_safe_command()` 先检查是否包含危险字符（`|`, `;`, `&&`, `>`, `$(`），再匹配白名单前缀。命中白名单的 Bash 命令在 DEFAULT 模式下也自动放行，大幅减少日常编程中的无效弹窗。

---

## 四、多 Agent 协作机制

当任务规模超出单 Agent 的上下文承载能力时，MMCode 自动激活**独立协作层**，支持 Coordinator 模式下的"Lead 调度 + Worker 执行"分工。

### Coordinator 模式架构

```mermaid
sequenceDiagram
    autonumber
    actor User as  用户
    participant Lead as  Lead Agent (Coordinator)
    participant W1 as  Worker-1 (实现)
    participant W2 as  Worker-2 (验证)
    participant Git as  Git Worktree
    participant MB as  Mailbox

    User->>Lead: 跨文件重构任务请求
    Lead->>Lead: 工具集收窄 (只剩调度工具)
    Lead->>W1: Agent(subagent_type=general-purpose, task="重构 A 模块")
    Lead->>W2: Agent(subagent_type=verification, task="检查改动正确性")

    activate W1
    W1->>Git: 进入隔离 worktree
    W1->>Git: 多文件编辑 (ReadFile/EditFile/Grep/Bash)
    W1->>MB: 发送 task-completed 通知
    deactivate W1

    activate W2
    W2->>Git: 同一个 worktree / 或独立 worktree
    W2->>Git: 只读检查 (ReadFile/Grep)
    W2->>MB: 发送 verification-result 通知
    deactivate W2

    MB->>Lead: 消费 Mailbox → <team-notification> 包装注入历史
    Lead->>Lead: 汇总 Worker 结果 → 向用户报告
    Lead->>Lead: TeamDelete → 解散团队
```

**Lead 工具集收窄的设计原理**：Coordinator 模式下 Lead 的工具集被强制限制为 5 个（Agent / SendMessage / TaskStop / SyntheticOutput / TeamDelete）。划线标准**不是读写能力，而是"会不会把大段内容灌进 Lead 的上下文"**——Lead 的上下文要装任务分解、队员状态和消息记录，一旦它能直接 ReadFile/Glob/Bash，模型就会忍不住自己去查，几千行代码进来，真正该留给调度的空间就没了。

**Worker 完成自动通知**：Worker 完成任务时自动触发 `<task-notification>`（由 Hook 或 Worker 自身在 exit 时触发），通过 Mailbox 投递。Lead 每轮迭代开头先 `_consume_mailbox()` 把所有 Worker 报告作为 `<team-notification>` user-role 消息注入历史，无需 Lead 主动轮询或 SendMessage 追问。

### Git Worktree 隔离

每个团队创建时，系统自动分配一个独立 Git worktree（`git worktree add <slug>`），Worker 在各自 worktree 内执行修改，互不污染主仓库。修改验证通过后，由 Lead（或 Worker 返回结果后用户决定）执行 merge——整个协作过程对主仓库保持只读，避免 Worker 间的中间态互相干扰。

### 后端自适应检测

`BackendDetection` 按优先级选择 Agent 间的通信/执行后端：
1. **tmux**：检测到 $TMUX 环境变量 → 每个 Worker 分配一个 tmux pane
2. **iTerm2**：检测到 iTerm2.app + Applescript 可用 → 新 tab 执行
3. **InProcess**：以上均不可用 → 在当前进程内以 Python 线程执行 Worker Agent

---

## 五、方案创新点与落地价值

### 1. 与同类工具的差异化定位

| 维度 | Cursor | Aider | MMCode |
|------|--------|-------|--------|
| 运行形态 | GUI 应用 | 终端 TUI | 终端 TUI（无备用屏滚动回看） |
| 上下文保护 | 隐式压缩 | 手动 `--auto-commits` | 两层保护：落盘（零损失）+ 自动压缩 + RecoveryState 结构化恢复 |
| MCP 集成 | 全量加载 | 不支持 MCP | 三模式延迟加载（eager/native/dispatch） |
| 跨会话记忆 | 项目级记忆 | 无内建 | 两级存储 + LLM 选择器智能召回 |
| 权限模型 | 弹窗疲劳 | 半自动 `--yes` | 四态权限矩阵 + 三层判定管道 |
| 多 Agent | 隐式（单线程） | 无 | Coordinator 模式 + Git worktree 隔离 |

### 2. 性能指标汇总

| 指标 | 数值 | 对比基准 | 技术手段 |
|------|------|----------|----------|
| MCP Token 压缩率 | **85%** | 全量加载 11K → 分发模式 ~1.7K tokens | 三模式延迟加载 + ToolSearch 按需展开 + mcp_call 统一入口 |
| 连续会话时长 | **≥ 8 小时** | 传统截断 2-3 小时失忆 | 两层上下文保护（落盘 + 自动压缩）+ RecoveryState 恢复块 |
| 权限弹窗频率 | **≤ 5 次/会话** | 平均 30+ 次 | 四态矩阵 + 安全命令白名单 + RuleEngine |
| 上下文保留率 | **100%** | 简单截断 17% | 结构化摘要 prompt（用户原始任务必须原样保留）+ 恢复块 + 尾部原文 |
| 跨文件重构耗时 | **↓ 60%** | 单 Agent 顺序迭代 | Coordinator 模式 + Worktree 并行 |
| Prefix Cache 命中率 | **~99%** | 动态 tools[] 导致 ~10% | 稳定 tools 数组 + cache_control 锚定 |

### 3. 企业落地价值

1. **轻量高性能，极低运行开销**：纯 Python 实现，单核 CPU 即可承载完整 Agent 运行时；MCP 工具零开销接入（DISPATCH 模式下 tools[] 数组完全不抖动），LLM prefix cache 稳定命中降低费用。
2. **多模型无缝接入**：`LLMClient` ABC 抽象支持 Anthropic / OpenAI / DeepSeek / 通义 / 豆包等所有兼容端点，用户通过 `config.yaml` 切换模型无需改动代码。
3. **安全合规与可追溯**：四态权限矩阵配合 Plan 模式，让 Agent 在"先规划后执行"的安全框架内工作；Hook 钩子可扩展审计日志、Slack 通知等集成。
4. **扩展生态友好**：MCP 协议支持 + Skills `.md` 格式定义 + Hook 事件驱动，三级扩展机制让企业可按需注入内部工具链、编码规范、安全检查逻辑。
