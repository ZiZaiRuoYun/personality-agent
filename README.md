# Personality Agent

Personality Agent 是一个实验性的 Stateful LLM Agent 项目，目标是在语言模型之外持续保存内部状态、记忆、关系与人格发展的依据，让连续性成为显式应用状态，而不只依靠 system prompt 模拟。

> 存在感来自状态连续，而不是计算连续。

短期 State、长期 Relationship 与 Persona 保持分离。Event 和证据保留来源及 root_cause_id，避免同源内容重复强化；CurrentBelief 是可重建的派生状态。LLM 负责语义解释，最终 Belief 聚合由确定性 Python 执行。

## MVP Goals

四项 **Accepted MVP Goals**：

1. 状态连续性。
2. 长期记忆能够正确召回。
3. RelationshipState 能够影响实际行为。
4. 人格更新不会因 Agent 自生成内容重复强化而产生自激漂移。

目标已接受不等于实现或验收完成。具体方案与测试场景仍需审核，不自动要求完整 Embedding 检索、Reflection 或 Persona Versioning。

## 当前进度与版本

当前是同步、单进程 Python CLI，固定使用 `user_001`。普通输入自动保存事件、更新状态与关系、分析记忆并解析 Claim；程序主要显示处理结果，尚无完整聊天回复生成闭环。

| Milestone | 当前源码中的能力 | 实现状态 |
|---|---|---|
| M01 — Event Persistence | Event 持久化、来源字段、历史查询 | 核心路径 Implemented |
| M02 — State & Relationship Persistence | 状态与关系加载/保存、简单确定性互动规则 | 核心路径 Implemented |
| M03 — Memory & Claim System | LLM Memory Analyzer、三类记忆及来源、Claim Resolver 的 create/link/skip、ClaimEvidence | 核心路径 Implemented；相关记忆召回闭环未完成 |
| M04 — Belief System | Scalar/Categorical Resolver、时间权重、独立 root 去重、CurrentBelief 保存与手动重算 | 两类 Resolver Implemented；Boolean/Unstructured Resolver 未实现 |
| M05 — Entity Layer | 第三方实体解析与分类机制 | Planned |
| M06 — State / Relationship → Behavior | 状态/关系影响实际行为 | Planned |
| M07 — Persona Evolution & Evidence Filter | 人格演化与防自激证据机制 | Planned |
| M08 — MVP Integration & Acceptance | 获批范围的集成与验收 | Planned |

Heartbeat Scheduler、完整 Reflection 等也尚未实现。存在测试文件或源码不代表 **Verified**：本次文档更新未运行测试，也不新增 Milestone 验收结论。

用户已确认的正式 Tag 基线为 **v0.1.5 → e817a8b**；用户提供的开发线信息为 **main / 5bc269c**，包含后续 Categorical Resolver 开发成果。本次未查询 Git；不据当前源码推断 Categorical 已随 v0.1.5 发布。Release Version 与 M01–M08 独立，新版本和发布由用户决定。

历史 0.1.1、0.1.4B、0.1.4C、0.1.4D.1 等编号及其映射保留在 [ROADMAP](docs/ROADMAP.md)。包元数据 `0.1.0`、CLI 横幅 `MVP v0.1` 和 `belief_v0.1` 不是新的正式 Release 标识。

## 快速启动

需要 Python **>=3.13**（仓库 `.python-version` 为 `3.13`）、uv，以及可用的 DeepSeek API 配置。以下在仓库根目录执行；是操作说明，本次未实际安装或启动验证。

```powershell
uv sync
```

若尚无 `.env`，从示例创建；已有配置时保留原文件：

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
```

编辑 `.env`，填入自己的 Key。以下仅为示例占位值：

```dotenv
LLM_PROVIDER=deepseek
LLM_MODEL=deepseek-flash
DEEPSEEK_API_KEY=your_api_key_here
DEEPSEEK_BASE_URL=https://api.deepseek.com
```

当前工厂只支持 `deepseek`，通过 `LLMClient` 接口隔离 Provider；DeepSeek 不是不可替换的长期依赖。模型名是源码默认值，本次未确认远端可用性。Memory/Claim 分析会发送输入内容到配置的 API；保留本地 `.env` 与数据库的私密性，不提交真实 Key 或业务数据。

```powershell
uv run python -m app.main
```

也可在已同步依赖的 PowerShell 环境激活虚拟环境后启动：

```powershell
.venv\Scripts\Activate.ps1
python -m app.main
```

启动会初始化数据库并执行代码中的轻量补列，加载或创建默认状态与关系。**LLM 配置缺失会退出，不能进入历史/状态查询命令**；有效配置不代表远端请求必然成功。普通消息可能调用外部 API，Belief 重算在本地执行。

依赖以 [pyproject.toml](pyproject.toml) 和 `uv.lock` 为准。实际持久化使用标准库 `sqlite3`；当前虽声明 SQLAlchemy 依赖，源码未采用其数据库接口。

## CLI

| 命令 | 行为 |
|---|---|
| `/history` | 最近 5 条 Event |
| `/state` | 当前 AgentState |
| `/relationship` | 当前用户的 RelationshipState |
| `/memories` | 最近 10 条 Memory；不是语义召回 |
| `/claims` | 当前用户最近最多 50 条 Claim 及证据 |
| `/resolve-claims` | 处理最早的最多 50 条无处理日志 Memory，可能调用 LLM |
| `/resolve-beliefs` | 对最近最多 50 条 Claim 中的 scalar/categorical 类型重算并保存 Belief |
| `/beliefs` | 最近计算的最多 100 条 CurrentBelief |
| `/reset-claims` | **清空** Claim、Evidence、Belief 和解析日志，保留 Event、Memory 及来源；执行前确认用途 |
| `/exit` | 退出 |

Belief 不随新增 Evidence 自动刷新；`/resolve-beliefs` 不是全量历史重建。未解析第三方 Memory 可以保留，但 Entity Layer 尚未实现；`deferred` 日志不表示自动重试队列。

## 数据与验证

SQLite 文件位于 `data/personality_agent.db`。Schema 目前有 **九张表**，覆盖事件、状态、关系、记忆、来源、Claim、Evidence、处理标记及当前 Belief；字段与事务边界见 [DATA](docs/DATA.md)，结构以 [schema.sql](db/schema.sql) 和 [database.py](db/database.py) 为准。

`tests/` 当前包含 Scalar、Categorical 与 Temporal 单元测试文件，没有据此确认完整 CLI、持久化、LLM 语义质量或四项 MVP 目标已通过验收。后续测试须隔离用户实际数据库；协作及验证要求见 [AGENTS.md](AGENTS.md)。

## 核心文档

| 文档 | 内容 |
|---|---|
| [AGENTS.md](AGENTS.md) | Codex 协作职责、开发范围、测试与 Git/数据库安全 |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | 模块职责、依赖与实际数据流 |
| [DATA.md](docs/DATA.md) | 表字段、约束、模型映射、来源与事务 |
| [DECISIONS.md](docs/DECISIONS.md) | Accepted 原则、MVP Baseline 及待确认机制 |
| [ROADMAP.md](docs/ROADMAP.md) | M01–M08、历史映射、验收差距与版本规则 |
| [PROMPTS.md](docs/PROMPTS.md) | 两类 Prompt、输出校验、Provider 参数及版本化提案 |

当前实现以源码为准，已确认设计以 DECISIONS 为依据；实现与原则有差异时报告差异，不自动推翻原则。详细研发进度和验收边界以 ROADMAP 与实际证据共同判断。
