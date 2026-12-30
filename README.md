# MMCode

> A terminal AI coding assistant — 多模型接入、MCP 扩展、子 Agent 协作、Git Worktree 隔离的终端编程智能体。

MMCode 是一个运行在终端里的 AI 编程助手，基于 Textual 构建 TUI，采用 ReAct 主循环驱动「思考 → 工具调用 → 结果观察」的自主闭环。它面向长会话、真实工程场景设计，重点解决上下文膨胀、MCP 工具 Token 占用、权限审批疲劳、跨会话记忆丢失和跨文件重构这五类问题。

## 核心特性

| 能力                  | 说明                                                                                             |
| ------------------- | ---------------------------------------------------------------------------------------------- |
| **多模型接入**           | `LLMClient` 会抽象屏蔽 Anthropic / OpenAI / OpenAI 兼容协议差异，DeepSeek、Kimi、GLM、MiniMax 均可直接接入          |
| **MCP 工具按需加载**      | 三模式加载策略（eager / native / dispatch）+ ToolSearch 按需展开，工具 schema 的 Token 占用可从约 11K 降至约 1.7K       |
| **上下文保护**           | 软阈值摘要 + 硬阈值强制压缩 + 结构化恢复块，长会话不会丢失关键决策链                                                          |
| **四态权限矩阵**          | `default` / `acceptEdits` / `plan` / `bypassPermissions`，配合危险命令黑名单、路径沙箱与 YAML 规则引擎             |
| **Skills 扩展**       | 项目级 → 用户级 → 内置三级加载，支持 `.md` 与 `skill.yaml + prompt.md` 两种格式                                    |
| **子 Agent 与团队协作**   | Coordinator 模式下 Lead 只做调度，Worker 执行具体任务，消息经 Mailbox 投递                                         |
| **Git Worktree 隔离** | 每个任务可开独立 worktree，改动互不污染主仓库                                                                    |
| **Hook 机制**         | session\_start / turn\_start / pre\_tool / tool\_result / file\_edit / session\_end 等事件可挂自定义逻辑 |
| **跨会话记忆**           | 用户级与项目级两级存储，每条记忆独立 `.md` + YAML frontmatter，由 LLM 选择器召回                                        |
| **两种交互形态**          | 交互式 TUI，以及 `-p` 非交互模式（适合脚本与 CI）；另有 `--remote` 浏览器界面                                            |

## 环境要求

- Python **3.11** 及以上
- Git（Worktree 相关功能需要仓库至少有一个 commit）
- Windows 需 PowerShell，macOS / Linux 需 bash

## 安装

```bash
git clone https://github.com/Nemophiliser/mmcode.git
cd mmcode

python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -e .
```

安装后可用的命令是 `mmcode`。

## 配置

在项目根目录创建 `.mmcode/config.yaml`：

```yaml
providers:
  # OpenAI 兼容协议：DeepSeek / Kimi / GLM / MiniMax 等
  - name: deepseek
    protocol: openai-compat
    base_url: https://api.deepseek.com/v1
    model: deepseek-chat
    api_key: ""          # 留空则回退读取环境变量 OPENAI_API_KEY
    thinking: false

  # Anthropic 官方
  # - name: anthropic-official
  #   protocol: anthropic
  #   base_url: https://api.anthropic.com
  #   model: claude-sonnet-4-20250514
  #   thinking: true
  #   api_key: ""

permission_mode: default      # default | acceptEdits | plan | bypassPermissions

# MCP Server（可选，stdio 模式需要本机有 node/npx）
# mcp_servers:
#   - name: context7
#     command: npx
#     args: ["-y", "@upstash/context7-mcp"]

enable_coordinator_mode: false
```

`api_key` 留空时按协议回退到环境变量：`anthropic` 读 `ANTHROPIC_API_KEY`，`openai` / `openai-compat` 读 `OPENAI_API_KEY`。

也可以把配置放到用户级 `~/.mmcode/config.yaml`，项目内配置会覆盖用户级配置。

## 使用

```bash
# 交互式 TUI
mmcode

# 指定权限模式
mmcode --mode plan

# 非交互：执行一次提示词并输出结果
mmcode -p "解释一下 mmcode/agent.py 的主循环"

# 非交互 + NDJSON 流式事件（适合管道与工具集成）
mmcode -p "列出所有 TODO" --output-format stream-json

# 浏览器界面：WebSocket 服务监听 0.0.0.0:18888
mmcode --remote
```

TUI 内以 `/` 开头的本地命令：

| 命令          | 作用                |
| ----------- | ----------------- |
| `/help`     | 查看全部命令            |
| `/status`   | 当前会话状态            |
| `/clear`    | 清空对话历史            |
| `/compact`  | 手动压缩上下文           |
| `/plan`     | 进入计划模式            |
| `/session`  | 会话管理              |
| `/mcp`      | 查看与刷新 MCP 工具      |
| `/memory`   | 查看记忆              |
| `/skill`    | 加载 / 管理 Skill     |
| `/sandbox`  | 沙箱与权限规则           |
| `/rewind`   | 回退文件改动            |
| `/worktree` | 创建、进入、退出 Worktree |

## 项目结构

```
mmcode/
├── agent.py            # ReAct 主循环，系统核心
├── client.py           # 多协议 LLM 客户端抽象
├── app.py              # Textual TUI
├── remote.py           # WebSocket 服务与浏览器界面
├── config.py           # 配置加载与校验
├── tools/              # 内置工具（文件、Shell、搜索、任务、团队…）
├── mcp/                # MCP 客户端、工具包装、加载策略
├── skills/             # Skill 加载、解析、执行与安装
├── teams/              # 团队、邮箱、Coordinator、后端检测
├── worktree/           # Git Worktree 管理与集成
├── memory/             # 记忆存储、召回、沉淀
├── permissions/        # 权限矩阵、规则引擎、路径沙箱
├── hooks/              # Hook 引擎与执行器
├── context/            # 上下文压缩与恢复
├── commands/           # 斜杠命令与处理器
└── prompts.py          # system prompt 构建
```

## 开发与测试

```bash
pip install pytest pytest-asyncio
python -m pytest -q
```

当前测试集约 700 个用例，覆盖 Agent 主循环、工具、权限、Hook、记忆、MCP、团队协作与 Worktree。

代码规范：commit message 用英文，变量命名用 `snake_case`。

## 说明

- `.mmcode/` 目录用于存放本地配置、会话、记忆与技能。
- 存储的 API Key 为明文，请勿提交或在共享环境中使用。
