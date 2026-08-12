# MiniClaude — 本地 AI Agent 运行时

MiniClaude 是一个从零实现的本地 AI Agent 系统（mini 版 Claude Code）。

它不是一个"调用大模型接口"的 Demo，而是一个完整的**本地 Agent 运行时**：守护进程常驻执行任务、类型化协议通信、ReAct Agent Loop 驱动、工具调用带参数校验与权限审批、执行过程事件化实时展示、上下文可治理可压缩、多轮会话可续接，并通过 TUI 把整个执行过程可视化。

```
用户目标
  → CLI / TUI
  → JSON-RPC 2.0 over NDJSON (TCP)
  → kama-core daemon
  → AgentRunner → AgentLoop
  → LLM Provider
  → ToolRegistry → PermissionManager
  → EventBus → Session Store
  → TUI 实时渲染 / events.jsonl 持久化 / trace 回放
```

## 特性

- **守护进程 + 多客户端架构**：`kama-core` daemon 常驻执行任务，`kama` CLI 与 `kama-tui` 作为客户端连接。TUI 崩溃不影响任务执行，后续可接入更多前端。
- **类型化 IPC 协议**：JSON-RPC 2.0 over NDJSON（TCP），命令、事件全部用 pydantic v2 建模，`type` 字段判别，`WIRE_PROTOCOL.md` 由脚本自动生成。
- **ReAct AgentLoop**：模型不仅输出文本，还能主动规划、发起工具调用、接收结果回填，多步执行直到完成目标。
- **工具系统与安全**：`ToolRegistry` 统一注册与管理工具，调用前做参数校验、权限审批，失败时分类处理并支持重试。
- **事件流外化**：`EventBus` 把 run / step / tool / llm 各层事件外化，写入 `events.jsonl` 并在 TUI 实时渲染，支持按 run 回放。
- **会话与记忆**：session / thread / notes / context 分层记忆，多轮对话无缝续接上下文。
- **上下文治理**：水位检测、tool_result 截断、自动/手动 compact 压缩，长会话不粗暴截断。
- **可扩展生态**：Skills、Subagents、MCP 外部工具接入同一套运行链路。
- **工程质量**：pytest 单测 + 集成测试、mypy strict、ruff，协议文档同源检查。

## 快速开始

### 环境要求

- Python 3.12
- [uv](https://docs.astral.sh/uv/)

### 安装与配置

```bash
uv sync                                   # 安装依赖
cp .env.example .env                      # 生成环境配置
# 编辑 .env，填入 ANTHROPIC_API_KEY，按需修改 KAMA_LLM_DEFAULT_MODEL 等
```

### 启动与使用

```bash
uv run kama-core                                      # 1. 启动守护进程（监听 127.0.0.1:7437）
uv run kama ping                                      # 2. 验证连通 → pong server=... uptime=...
uv run kama run --goal "你的目标"                       # 3. 让 Agent 规划并执行一个任务
uv run kama-tui                                       # 或打开 TUI 交互界面
```

## CLI

| 命令 | 说明 |
|------|------|
| `kama ping` | 探测 daemon 是否在线 |
| `kama run --goal "..."` | 让 Agent 完成一个目标 |
| `kama chat` | 启动多轮对话会话 |
| `kama core start \| stop \| status` | 管理守护进程 |
| `kama trace [run_id]` | 查看系统级时间线（ipc / event / llm 三层） |
| `kama --version` | 版本信息 |

## 配置

优先级（低 → 高）：**内建默认值 → `~/.kama/config.toml` → `.env` → 系统环境变量**。

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `KAMA_CONFIG` | `~/.kama/config.toml` | 覆盖配置文件路径 |
| `KAMA_HOST` | `127.0.0.1` | TCP 监听地址 |
| `KAMA_PORT` | `7437` | TCP 监听端口 |
| `KAMA_LOG_LEVEL` | `INFO` | 日志级别（DEBUG / INFO / WARNING / ERROR） |
| `KAMA_LOG_FILE` | `~/.kama/logs/core.log` | 日志文件路径（留空则仅输出 stderr） |
| `KAMA_LOG_FORMAT` | `text` | 日志格式（`text` 或 `json`） |
| `KAMA_LLM_DEFAULT_MODEL` | — | 默认 LLM 模型 |
| `KAMA_MAX_STEPS` | — | Agent 单次运行最大步数 |

## 项目结构

```text
src/mini_claude/
├── cli/          # kama 命令行客户端
├── core/         # 守护进程
│   ├── bus/      # 类型化协议模型（envelope / commands / events）
│   ├── transport/# TCP socket server / client / IPC 广播
│   ├── llm/      # LLM Provider 抽象与实现（流式 + prompt caching）
│   ├── tools/    # 工具注册、参数校验与调用
│   │   └── builtin/  # bash / read_file / write_file / task_* 等内置工具
│   ├── permissions/  # 权限审批（policy / manager / storage）
│   ├── events/   # EventBus 与事件写入
│   ├── trace/    # 系统级时间线记录与回放
│   ├── session/  # 会话、thread、notes 分层记忆
│   ├── compact/  # 上下文水位与压缩
│   ├── skills/   # Skills 加载与内置技能
│   ├── subagent/ # 子 Agent 注册与派生
│   ├── agents/   # Agent 配置（planner / executor / reviewer）
│   ├── task/     # 任务管理
│   ├── mcp/      # MCP 客户端 / 服务 / 工具接入
│   └── app.py    # daemon 入口
└── tui/          # kama-tui 终端界面

tests/              # 单元测试 + 集成测试
scripts/            # 协议文档生成等工具脚本
WIRE_PROTOCOL.md    # 协议契约文档（自动生成）
```

## 协议

所有命令、响应、事件通过 **JSON-RPC 2.0 over NDJSON** 在 TCP 连接上传输。

- 命令（client → server）：`core.ping`、`agent.run`、`event.subscribe`、`session.create`、`session.send_message`、`session.get_history`、`session.close`
- 事件（server → client）：`run.*`、`step.*`、`tool.call_*`、`llm.*`、`log.line`、`session.*`

模型定义见 `src/mini_claude/core/bus/`，完整契约见 [WIRE_PROTOCOL.md](WIRE_PROTOCOL.md)。修改协议模型后需重新生成：

```bash
make docs        # 或 uv run python scripts/gen_protocol_doc.py
```

## 开发

```bash
uv run ruff check src tests scripts   # lint
uv run mypy src                       # 类型检查
uv run pytest tests/unit -v           # 单元测试（无需启动 daemon）
uv run pytest tests/integration -v    # 集成测试（自动拉起 daemon）
make verify-s0                        # 完整验证（lint + 类型 + 测试 + 协议同源检查）
```

## 文档

- [CLAUDE.md](CLAUDE.md) — 项目开发指南（架构、命令、代码规范）
- [RUNBOOK.md](RUNBOOK.md) — 运维手册（日常操作、配置、常见错误）

## License

[MIT](LICENSE)
