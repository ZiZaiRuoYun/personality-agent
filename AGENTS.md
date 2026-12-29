# Personality Agent — Repository Collaboration Rules

适用于本仓库的研发和文档任务。遵守用户当前明确的范围与授权；遇到设计冲突先报告，不擅自改写已确认原则。

## 角色与事实依据

- 用户：架构最终决策、关键变更审核、Milestone 验收、Git 发布审批。
- ChatGPT Projects：需求讨论、架构设计、算法方案、技术决策与研发路线图维护。
- Codex：阅读真实源码，实现已批准任务及其范围内的重构、测试和问题排查。
- GitHub：源代码、版本历史、分支与 Tag 的事实依据。

判断当前实现以仓库源码为准，不以历史聊天中的实现描述替代源码；已确认设计原则以 [DECISIONS.md](docs/DECISIONS.md) 为依据。代码与已确认原则冲突时，报告差异及影响，不擅自推翻原则或大范围重构。临时实现行为不自动成为永久架构决策。

## 按任务阅读文档

| 文档 | 何时参考 |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | 系统模块、职责、依赖与数据流 |
| [DATA.md](docs/DATA.md) | 字段、约束、数据关系、事务及迁移边界 |
| [DECISIONS.md](docs/DECISIONS.md) | Accepted 原则、MVP Baseline 与 Needs Confirmation 机制 |
| [ROADMAP.md](docs/ROADMAP.md) | M01–M08、实现状态、核心目标与验收范围 |
| [PROMPTS.md](docs/PROMPTS.md) | LLM 语义分析、输出契约、Provider 与 Prompt 变更 |

小任务不必重复完整读取所有文档；重大架构或数据模型任务必须检查相关决策。README 提供当前项目概览，具体实现、发布范围与验证状态分别核对源码、ROADMAP 及实际执行证据。环境与依赖参考 pyproject.toml。

## 开发边界与原则

1. 先阅读相关实现及测试，再提出修改；只完成用户明确批准的范围，不随意重构稳定模块。
2. 核心架构变化先提出方案、影响范围及取舍，等待用户确认后实现；已有授权不重复请求。
3. 保持数据库结构和公开接口兼容；不以任务中的一般开发授权替代所需的迁移批准。
4. Event、Memory、ClaimEvidence 保留来源与因果信息，包括相关 Event/Memory 标识和 root_cause_id 传递；避免同源证据重复强化。
5. CurrentBelief 是可重建的派生状态，不是原始事实；LLM 负责语义解释，最终 Belief 聚合由确定性 Python 执行。
6. Agent 自生成内容不能无条件强化自身人格或信念；Heartbeat 不等于每次触发都调用 LLM。
7. 未经批准不删除或原地改写历史 Memory；未解析第三方信息不强制绑定到用户或其他实体。
8. 区分 Prompt 指令与代码保证、Accepted 原则与未决机制；不自行实现 Proposed 方案或扩大 MVP 范围。

## 测试与验证

- 新功能包含适当的 pytest 测试及边界条件；已批准实现任务允许运行相关非破坏性测试，用户明确禁止时不运行。
- 当前 tests/ 主要为 scalar、categorical 和 temporal 单元测试。选择与改动相关的测试，不把现有文件视为通过记录。
- 测试使用隔离的临时数据库/测试数据；未经批准不得重置、清空、破坏或修改用户现有 SQLite 数据，包括 data/personality_agent.db。运行数据库相关代码前确认其目标路径及副作用。
- 区分既有失败与本次引入的失败；证据不足时说明无法归因，不猜测。
- 未实际执行不能报告通过；静态审查、测试通过和完整 Milestone 验收分别记录。
- 报告实际执行命令、结果及未覆盖范围；不虚构测试、模型质量、参数校准或验收结论。

## Git 与数据库安全

以下操作必须获得用户明确批准，不因一般实现或文档任务自动获准：

- Git Commit、Push、Merge、Rebase、Tag 或发布 Release。
- Force Push 或重写已有 Git 历史。
- 删除分支、重置数据库或清空业务数据。
- 破坏性数据库迁移，以及修改生产或用户实际数据。

普通源码阅读、Git 状态检查、Diff 和只读历史查询不需要额外批准，但用户当前任务禁止 Git 操作时仍不得执行。

## 当前基线与研发状态

- 项目处于 MVP 阶段；用户已确认正式 Git Tag 基线 v0.1.5，main 可包含后续开发成果。不要将开发中代码自动归入该 Release。
- 当前阶段编号采用 M01–M08，与 Release Version 独立；新阶段编号、版本号和发布时间由用户审核，不改写历史编号或 Tag。
- Scalar/Categorical Belief Resolver 已有实现；Boolean Resolver、Entity Layer、行为耦合和 Persona Evolution 尚未实现。具体进度随源码和 [ROADMAP.md](docs/ROADMAP.md) 核对，存在实现不等于 Verified。
- 四项 Accepted MVP Goals：状态连续性、长期记忆正确召回、RelationshipState 影响实际行为、人格更新防自激漂移。具体实现与测试场景需审核，不自动要求完整 Embedding、Reflection 或 Persona Versioning。

## 完成报告与文档同步

每次完成实现或文档任务，简要报告：

1. 修改的文件。
2. 完成的内容。
3. 实际测试命令与结果；未运行则明确说明。
4. 剩余风险、限制或未验证事项。
5. 是否需要同步长期文档；超出本次授权范围时只提醒，不擅自修改。

完成重要 Milestone 后提醒更新相关 docs/，并由用户完成验收与发布审批。
