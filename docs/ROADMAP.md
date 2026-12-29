# Personality Agent — Roadmap & Version Policy

> 整理日期：2026-11-11（Asia/Shanghai）。  
> Release 基线及远端引用信息来自用户确认；本次定向修订依据用户补充的历史研发记录与 Accepted MVP Goals，采用 M01–M08 作为当前研发阶段编号规划，具体实现方式与测试场景仍待审核。  
> 当前实现依据工作区源码静态审查，不代表正式 Tag 的功能清单。本次未执行测试、程序、数据库或 Git 操作，未查询 Tag/提交历史，未创建或更改版本标签。
> 测试基线记录更新：2026-12-29（Asia/Shanghai）。§7 根据用户提供的实际执行记录补录早期收集错误和两次成功运行；此次文档更新未重新运行测试。

## 1. Release Version, Milestone & Development Status

以下版本管理区分由用户确认；当前采用 M01–M08 编号规划，未来新增阶段编号、具体范围及新 Release 的版本号与发布时间仍由用户审核决定。

| 维度 | 规则 |
|---|---|
| Release Version | 如 v0.1.5，表示正式版本标识；用户决定版本号、发布时间和发布范围 |
| Milestone | 使用独立 M01、M02 等编号表达研发阶段，不再用 0.1.4D.1 一类版本式编号命名新阶段 |
| Development Status | Implemented=有源码实现；Verified=存在对应测试/验收执行结果；Planned=尚未实现或接入 |
| 规划批准状态 | Proposed/待审核与实现状态独立；代码存在不自动批准阶段范围，设计 Accepted 也不等于功能已完成 |

阶段内混合状态用“部分 Implemented，其余 Planned”表达，不用单个完成勾选掩盖缺口。Verification Status 独立列为 Verified、Partially Verified（仅限定子范围有执行证据）或 Not Verified/未提供验收证据；没有运行记录不能填 Verified，也不能填 Failed。

Milestone 与 Release 不一一对应：一个阶段可跨多个版本，一个版本可包含多个阶段的部分成果。阶段号不决定下一个版本号，完成阶段也不自动触发发布。保留历史编号和版本引用，不重命名或修改既有 Tag。本文件不指定新 Release，不赋予 Git 操作授权。

验收记录应包含具体范围、测试/场景、运行环境、输入或固定时间条件、执行日期、结果、对应代码基线及用户审核结论；仅有文件、README 勾选、ADR Accepted 或正式 Tag 均不能单独证明所有功能 Verified。

## 2. Confirmed Version Baseline

| 项目 | 本次用户提供并确认的信息 | 本文使用边界 |
|---|---|---|
| 当前正式 Release 基线 | v0.1.5，最新已确认版本标签 | 不推断该 Tag 包含所有工作区能力或已完成全部验收 |
| Tag 指向 | e817a8b | 用户说明 GitHub 已核验；本次未自行查询或验证 |
| 当前远端 main | 5bc269c，包含后续 Categorical Resolver 开发提交 | 作为用户提供的开发线信息，不升级为新的正式版本 |
| 当前工作区 | 本次静态读取的源码，含 Scalar/Categorical Resolver | 未用 Git 核对与上述提交的逐文件对应关系 |

v0.1.5 是正式 Tag 基线；开发中 main 和当前可见实现另行记录。本文不从编号或提交引用推断各历史版本的功能，也不声明 Categorical Resolver 已随 v0.1.5 发布。

[pyproject.toml](../pyproject.toml) 的包元数据仍为 0.1.0，CLI 横幅为 MVP v0.1，Resolver 版本字符串为 belief_v0.1。这些标识不替代用户确认的 Release Version；本次只记录差异，不同步修改。未来是否及如何统一这些标识需用户决定。

## 3. MVP Goals & Acceptance Boundary

依据：本次用户审核补充的历史架构讨论确认，以及 [README：MVP Goals](../README.md)、[ARCHITECTURE §2、§12](ARCHITECTURE.md)、[DECISIONS：PA-ADR-001、003、008、009、011](DECISIONS.md)。历史确认来自用户，不是通过源码核验历史决策过程。

**Accepted MVP Goals：以下四项核心目标已由历史架构讨论确认，并由用户在本次审核补充：**

1. 状态连续性。
2. 长期记忆能够正确召回。
3. RelationshipState 能够影响实际行为。
4. 人格更新不会因为 Agent 自生成内容重复强化而产生自激漂移。

接受目标不等于已经实现或验收通过。CurrentBelief 的可重建性及证据追踪是支撑基础；当前重点仍是基础设施，不将目标闭环写成已完成功能。

以下具体实现方式与测试场景仍需在对应 Milestone 审核，不是本次实施任务；其中当前信念一行是支撑性验收，不新增第五项核心目标：

| 目标 | 候选验收条件 | 当前差距 |
|---|---|---|
| 状态连续性（Accepted MVP Goal） | 受控场景中保存、重启加载 Event/State/Relationship，不把短期状态当人格 | 有实现，无本次重启/恢复测试结果 |
| 长期记忆正确召回（Accepted MVP Goal） | 在获批的受控场景中正确召回相关长期记忆，保留来源；有价值输入可入库、普通闲聊可不入库、第三方不强制绑定用户；具体召回实现和判断标准待审核 | 有 LLM 提取与 provenance，但没有相关记忆召回闭环；近期列表不等于正确召回，语义质量及来源一致性未验收 |
| 当前信念 | 在固定 Evidence、版本、参考时间下验证 scalar/categorical 值、状态、计数与同根去重 | 当前 24 项单元测试已通过（见 §7）；无完整复算记录，CLI 有数量限制，完整集成仍未验收 |
| RelationshipState 影响实际行为（Accepted MVP Goal） | 在用户批准的有限场景中展示 RelationshipState 对实际行为的影响，区分 State/Relationship 与 Persona | 当前无行为选择或回复生成闭环 |
| 人格更新防自激漂移（Accepted MVP Goal） | 在获批场景中验证 Agent 自生成内容不会因重复强化而导致人格更新自激漂移；具体机制与测试门槛待审核 | 无 Persona 更新或 Evidence Filter，尚未实现该目标 |

M01–M08 不表示本次将全部长期研究方向强制纳入最近一次 Release。Boolean Resolver 虽未实现，是否为 M04/M08 的必需项待审核；不把类型声明自动转成开发要求。Embedding、完整反思、Heartbeat 调度、所有 Provider、完整人格版本/回滚、记忆巩固或全面参数校准也不自动成为当前验收硬门槛。需要支撑既定有限验收场景的最小上下文/检索范围另行确认，不扩大为通用检索平台。

## 4. Current Milestone Numbering Plan

下表 M01–M08 已由用户确认采用为当前研发阶段编号规划；具体实现范围和验收场景仍待审核，不是对历史 Release 或 Tag 的重新命名。状态基于当前工作区及 §7 的执行记录；M04 仅部分单元范围获得验证，所有阶段均未因此完成整体验收。

| 编号 | 名称 / 职责 | Implementation Status | Verification Status |
|---|---|---|---|
| M01 | Event Persistence：原始事件与来源基础 | 核心用户消息路径 Implemented；多源接入 Planned | Not Verified |
| M02 | State & Relationship Persistence：分离状态与持久快照 | 简单规则及加载保存 Implemented；语义更新 Planned | Not Verified |
| M03 | Memory & Claim System：选择性记忆、语义槽与证据 | 核心路径 Implemented；恢复、语义验收及实体衔接未闭环 | Not Verified |
| M04 | Belief System：确定性聚合与派生存储 | Scalar/Categorical Implemented；Boolean/Unstructured Planned | Partially Verified；仅当前 24 项单元测试通过，见 §7 |
| M05 | Entity Layer：三类第三方/未知主体区分 | Planned；当前 subject_id=None 只属前置处理 | Not Verified / 尚无实现 |
| M06 | State / Relationship → Behavior：状态影响行为 | Planned | Not Verified / 尚无实现 |
| M07 | Persona Evolution & Evidence Filter：受控人格变化 | Planned | Not Verified / 尚无实现 |
| M08 | MVP Integration & Acceptance：批准范围的全链路验收 | Planned；CLI 已串起部分基础路径，不等于阶段完成 | Not Verified |

## 5. Stage Scope, Gaps & Candidate Exit Criteria

本节所有未来验收条件均待用户批准；验收可以记录限制及处理结论，不要求未经批准进行大规模重构。

### M01 — Event Persistence

- 已实现：Event ID、默认自身 root、来源字段、SQLite INSERT、近期历史命令。
- 缺口：未验证重启持久性、异常写入及序列化边界；跨事件父子链及多源生产未接入，是否纳入本阶段验收待确认。
- 候选验收：用户消息字段和 ID/root 符合约定；保存/读取/重启后内容可追踪；失败不被报告为成功；明确当前只覆盖用户输入。
- 依据：[models/event.py](../models/event.py)、[db/database.py](../db/database.py)、[app/main.py](../app/main.py)。

### M02 — State & Relationship Persistence

- 已实现：单例 AgentState、按主体 Relationship、默认创建与 UPSERT、确定性更新与截断。
- 缺口：State 只减少精力/社交需求；Relationship 只做互动计数和小幅加分，trust 无变化规则。没有内容驱动判断或行为耦合。
- 候选验收：固定 Event 下更新和范围符合当前规则，主体隔离正确，重启恢复当前快照；把现有规则验收与未来语义模型分开，不要求先实现 M06。
- 依据：[state/engine.py](../state/engine.py)、[relationship/engine.py](../relationship/engine.py)、[DATA §3.2、§3.3](DATA.md)。

### M03 — Memory & Claim System

- 已实现：Analyzer JSON/Pydantic 候选、最多五条；Memory+Source；Claim create/link/skip；证据及处理日志；手动处理无日志 Memory。正式记忆保留来源，未解析主体不绑定到用户。
- 缺口：无相关记忆检索闭环；第三方与 unknown 转成 None 后失去结构化区别；日志与证据分事务；候选槽默认最多 50 条；结构校验不能证明语义正确。
- 候选验收：受控输入覆盖闲聊、用户事实/偏好、计划、第三方与未知主体；create/link/skip 不损失既有证据；检查 root 传递、跨主体拒绝、无来源失败、API/JSON 错误后的持久状态；定义重复处理与 deferred 的当前边界，而不默认自动重试已获批准。
- 核心目标交叉引用：长期记忆正确召回是 Accepted MVP Goal；需审核其最小实现、相关/不相关记忆的判断场景及端到端验证，不能以提取入库或 /memories 列表替代验收，也不预设必须采用完整 Embedding 检索。
- 依据：[memory/analyzer.py](../memory/analyzer.py)、[memory/engine.py](../memory/engine.py)、[claim/engine.py](../claim/engine.py)、[claim/resolver.py](../claim/resolver.py)、[DATA §5、§8](DATA.md)。

### M04 — Belief System

- 已实现：Scalar、Categorical、标签基础归一化、root 去重、时间权重、置信度和非确定状态、CurrentBelief UPSERT、手动 /resolve-beliefs。
- 已接受 MVP Baseline：综合强度/置信度/时间权重；默认 90 天半衰期；独立 root 去重；Scalar 符合条件的最新独立证据奖励 15%；允许 uncertain/mixed。见 [PA-ADR-012](DECISIONS.md)。Accepted 不等于已校准。
- 缺口：Boolean Resolver 无实现，Unstructured 无聚合或专用结果字段；无自动重算/过期标记或历史快照；Categorical 阈值、奖励细节、不同 Claim 的时间策略及长期稳定性仍待确认。
- 验证状态：Partially Verified。现有 Scalar、Categorical、Temporal 共 24 项单元测试在两次模块方式运行中全部通过；仅这些现有用例范围 Verified，不表示参数已校准或 M04 完整验收。
- 候选验收：已有单元结果见 §7；继续验证与批准场景相关的未覆盖缺值、同根冲突、零权重、混合时区和阈值边界；固定 now 检查复算，补充持久化与完整集成验证；明确不支持类型的处理及 50 条上限，不把手动入口称为全量重建。Boolean 是否为必需交付项由用户决定。
- 依据：[belief/scalar_resolver.py](../belief/scalar_resolver.py)、[belief/categorical_resolver.py](../belief/categorical_resolver.py)、[belief/temporal.py](../belief/temporal.py)、[models/current_belief.py](../models/current_belief.py)、[DATA §6](DATA.md)。

### M05 — Entity Layer

- 已确认原则：未解析第三方可保留 Memory、不强制绑定；未来区分 Resolved Third Party、Unresolved Third Party、Generic Unknown。
- 未实现：Entity Layer 及三类的正式表达；当前 deferred 日志不是最终队列设计。实体 ID、别名合并、重绑定、自动重试仍 Needs Confirmation。
- 候选验收：先批准实体范围与必要接口；批准场景中三类主体可区分，不误归用户，来源不丢失；对不确定信息保留不确定性。尚未批准的合并/重试机制不预设为必须实现的验收项。
- 依赖：M03 的主体与来源语义；后续第三方 Belief 接入需与 M04 一致。
- 依据：[PA-ADR-007](DECISIONS.md)、[memory/engine.py](../memory/engine.py)、[DATA §4、§5](DATA.md)。

### M06 — State / Relationship → Behavior

- 当前无行为策略、上下文组装或状态驱动回复生成；打印状态不算行为耦合。
- 候选验收：先批准有限行为场景及最小接口；在可比较输入下展示状态/关系影响，区分短期 State 与关系/Persona；所用记忆或信念有来源，不把自生成输出当新增独立证据。具体语气、策略和数值效果不由本文件决定。
- 依赖：M02；若消费 Memory/Belief 则依赖 M03/M04；第三方行为场景才要求相应 M05 能力。M05 并非所有行为场景的强制前置。
- 依据：[ARCHITECTURE §10、§12](ARCHITECTURE.md)、[PA-ADR-008](DECISIONS.md)、[app/main.py](../app/main.py)。

### M07 — Persona Evolution & Evidence Filter

- 当前无 Persona 模型、人格更新入口或完整 Evidence Filter；root 去重只是基础。
- 候选验收：先确认最小 Persona 表达及证据准入规则；受控场景中可追溯更新依据，同源派生内容不会重复强化，自生成内容不能无条件更新人格；不把一次短期波动直接当人格改变。版本化、撤销和阈值机制范围需另行确认，不强加完整系统。
- 依赖：M03/M04 的证据基础、M02 的状态分离；若通过行为反馈演化，需 M06 的对应接口。
- 依据：[PA-ADR-005、008、009](DECISIONS.md)、[ARCHITECTURE §12](ARCHITECTURE.md)。

### M08 — MVP Integration & Acceptance

- 当前仅有 CLI 贯通 Event→State/Relationship→Memory→Claim，以及手动 Belief，尚无完整 Agent 行为闭环或整体验收。
- 候选验收：用户先冻结本次 MVP 范围与已知限制；记录相应阶段结果；用受控端到端场景检查状态连续、来源、信念、批准的行为/人格能力以及异常后的数据边界；文档与实际发布范围一致。局部单元通过不能代替集成验收，发布仍由用户决定。
- 依赖：本轮获批交付的阶段。若 M05 或 M07 的扩展机制延期，记录范围和排除项；若正确召回、关系影响实际行为或人格更新防自激等任一核心目标仍未满足，必须记录为 MVP 验收缺口，不能通过延期机制或局部 Release 宣称四项核心目标已全部通过。
- 依据：[ARCHITECTURE §4、§13](ARCHITECTURE.md)、[DATA §8、§11](DATA.md)、[PA-ADR-011](DECISIONS.md)。

## 6. Historical Mapping — Preserve, Do Not Infer

以下映射来自用户本次确认的历史研发记录，采用当前 M01–M08 编号规划归档，不改变历史名称或版本身份。这些历史标识不代表对应 Git Tag，也不代表已完成本次测试验收；旧版 README 的历史勾选不视为本次 Verified。

| 历史标识 | 已确认的历史职责 / 来源 | 对应当前阶段 | 验证及版本边界 |
|---|---|---|---|
| 0.1.1 | Event Persistence；用户历史研发记录确认 | M01 | 不据此认定对应 Git Tag 或已通过本次验收 |
| 0.1.2 | AgentState Persistence；用户历史研发记录确认 | M02 的 State 部分 | 同上 |
| 0.1.3 | RelationshipState；用户历史研发记录确认 | M02 的 Relationship 部分 | 同上 |
| 0.1.4 | Memory Engine 基础；用户历史研发记录确认 | M03 的 Memory 基础部分 | 同上，不额外推断其已包含后续 Claim 能力 |
| 0.1.4B | LLM Memory Analyzer 抽象；用户历史研发记录确认 | M03 | 不据此认定对应 Git Tag 或已通过本次验收 |
| 0.1.4C | Claim Resolver、ClaimEvidence 处理；用户历史研发记录确认 | M03 | 同上 |
| 0.1.4D.1 | Claim.value_type、ClaimEvidence.evidence_label、Temporal Weight、CurrentBelief、Scalar Resolver；用户历史研发记录确认 | M04 | 同上，不追加未提供的历史功能或版本编号 |
| v0.1.5 | 用户确认的正式 Release Tag 基线，指向 e817a8b | Release，不强制对应单个 M 阶段 | 未核对 Tag 功能，不声明 M01–M04 在此版本已全部交付 |
| 后续 Categorical Resolver 开发（未提供历史版本编号） | 用户历史研发记录确认归入 Belief System；前次用户另提供 main / 5bc269c 开发线信息 | M04 | 不编造历史版本编号，不视为新 Release；不据引用推定测试、校准或验收通过 |

如补充更多历史编号，保留原文并增加来源；不能删除历史或声称缺少当前文档记录的编号从未存在。上述映射及 M01–M08 当前编号规划已由用户确认，未来新增阶段编号仍需用户审核。

## 7. Verification Inventory

本节证据来自用户提供并确认的实际执行记录，其中第二次成功运行由 Codex 在授权环境中复核。此次文档更新只补录结果，没有重新执行 pytest。静态清单为三个文件、24 个 `test_` 函数；后续两次成功运行实际执行了 24 项。没有提供覆盖率报告，不推断覆盖率。

### 7.1 Execution Records

| 记录 | 实际命令 | 收集 / 执行结果 | 来源与边界 |
|---|---|---|---|
| 早期基线尝试 | `uv run pytest -q` | 成功收集 0 项；Passed 0、Failed 0、Skipped 0、Collection Error 3 | 用户提供的早期记录；三个测试文件均因 `ModuleNotFoundError: No module named 'belief'` 在收集阶段中止，未执行断言 |
| 第一次成功运行 | `uv run --no-sync --offline python -m pytest -q` | `24 passed in 0.15s`；Passed 24、Failed 0、Skipped 0、Error 0 | 用户提供的实际执行记录；完整环境详情、退出码未单独提供，不补写 |
| 第二次成功运行 | `uv run --no-sync --offline python -m pytest -q` | `24 passed in 0.09s`；Passed 24、Failed 0、Skipped 0、Error 0；退出码 0 | 用户确认的 Codex 授权环境复核记录 |

第二次环境：Windows PowerShell，工作目录 `D:\Projects\personality-agent`，解释器 `D:\Projects\personality-agent\.venv\Scripts\python.exe`，Python 3.13.13、pytest 9.2.0。记录的安全环境变量为 `UV_NO_SYNC=1`、`UV_FROZEN=1`、`UV_OFFLINE=1`、`UV_PYTHON_DOWNLOADS=never`、`PYTHONDONTWRITEBYTECODE=1`；未安装或升级依赖，未访问用户实际 SQLite 数据或外部 LLM/API。

2026-12-29 是本次补录日期，不为未单独提供日期的执行记录补造时间。测试对象为当时工作区，未将其核验到正式 Tag 或特定提交；不据此给 v0.1.5 或 main 的全部内容追认验收。

### 7.2 Verified Unit Scope

| 文件 | 用例数（静态分布） | 已描述的场景 | Verification Status |
|---|---|---|---|
| [test_scalar_belief.py](../tests/test_scalar_belief.py) | 7 | 单证据、相反值、root 去重、时间权重、非衰减 skill、缺值、最新奖励 | Verified，仅现有单元用例；依据 §7.1 两次全套通过记录 |
| [test_categorical_belief.py](../tests/test_categorical_belief.py) | 7 | 单类、多根一致、冲突、最新优势、同根、缺标签、标签归一化 | Verified，仅现有单元用例；不代表阈值已校准 |
| [test_temporal_weight.py](../tests/test_temporal_weight.py) | 10 | 当前偏好及 90/180 天、goal、非衰减类型、缺时间、未来时间 | Verified，仅现有单元用例；不代表全部 Claim 时间策略获批 |

当前 tests/ 未见 Event/状态持久化、事务、Analyzer/Claim/LLM 集成、CLI 或整体验收测试文件。上述记录不证明数据库兼容性、端到端行为、LLM 质量或参数校准；未覆盖边界仍需验证。不存在文件不表示所有历史人工验证从未发生，但本节没有这些能力的验收证据。M04 为 Partially Verified，M01–M08 及四项 Accepted MVP Goals 均未因此整体完成验收。

### 7.3 Recommended Entry Point

从仓库根目录使用现有虚拟环境，推荐命令为：

```powershell
uv run --no-sync --offline python -m pytest -q
```

早期控制台 `pytest` 入口无法导入 belief，而同环境的 Python 可定位该包，模块入口也成功收集并通过。已有对照支持原收集错误与启动入口的模块搜索路径差异有关，不是已发现的 Belief 断言失败。无需据此立即永久修改 pytest 配置；若要支持直接 `pytest` 入口，配置或项目安装方案另行审核。本次未实施路径修复，也不把模块方式通过推广为所有启动方式均可用。

## 8. Proposed Priority & Dependencies

以下为待审核排序，没有日期承诺、并行开发授权或版本分配：

1. 基于已采用的 M01–M08 编号和已确认历史映射，审核具体实现范围及验收证据规则；优先补齐现有 M01–M04 的验证与已知边界结论，避免将未运行代码标为已验收。
2. 在 M04 范围内确认 Categorical 参数/时间策略与 Boolean 是否必需；处理影响当前数据可信度与恢复的风险，具体修复先审核，不在文档任务实施。
3. 审核 M05、M06 的最小范围；Entity 机制先决策后实现，用户自身行为场景不必被未确定的第三方机制阻塞。
4. 在证据链和行为接口明确后规划 M07；最后按用户冻结范围做 M08 集成验收，再由用户决定 Release。

概念依赖为 M01→M02/M03，M03→M04/M05，M02 与所消费的 M03/M04→M06，证据基础及必要的行为反馈→M07，获批阶段→M08。这不是必须一次全部完成的严格线性发布顺序。

## 9. Known Risks — Recorded, Not Fixed Here

| 风险 | 当前影响 | 涉及阶段 / 依据 |
|---|---|---|
| 局部事务、日志与证据分开提交 | 已提交证据可能无日志，后续重处理可能重复建槽或触发唯一约束 | M03/M08；[DATA §8](DATA.md)、[db/database.py](../db/database.py) |
| Claim 默认查询 50 条且不筛 active | 槽匹配、展示及 Belief 重算不覆盖全部历史 | M03/M04；[db/database.py](../db/database.py) |
| Belief 手动刷新、无完整复算快照 | 结果可能陈旧，历史参考时间和贡献难以完整恢复 | M04/M08；[DATA §6](DATA.md) |
| LLM 结构校验不保证语义、Prompt 有无效 JSON 示例 | 抽取/链接质量与错误恢复待验收，无自动重试 | M03；[claim/resolver.py](../claim/resolver.py)、[ARCHITECTURE §8](ARCHITECTURE.md) |
| 模型/SQL 约束不同，root 无外键一致性保证 | 绕过应用可能形成非法值或来源不一致 | M01–M04；[DATA §2、§10](DATA.md) |
| 新旧库 value_type 默认不同、迁移非完整对齐框架 | 兼容性和初始化失败恢复未经验证 | M03/M08；[DATA §9](DATA.md) |
| naive/aware 时间、同时间无次排序键、零权重处理差异 | 时间比较、并列选择与计数边界需验证 | M04；[belief/scalar_resolver.py](../belief/scalar_resolver.py)、[DATA §6](DATA.md) |
| 每个用户输入新 root | 去重不能识别全部相关重复信息或完整防自激 | M03/M07；[PA-ADR-005](DECISIONS.md) |
| deferred 不自动重入、主体类别转换丢失区别 | 不能当作已完成 Entity Layer 或最终重试方案 | M05；[PA-ADR-007](DECISIONS.md) |
| CLI 启动依赖 LLM 配置 | 配置错误也无法进入历史/状态查询 | M08；[app/main.py](../app/main.py) |
| 当前版本/文档标识不统一 | README 已更新；包版本、横幅及 Resolver 版本仍与 Release 标识不同，不能代替发布验收 | 全阶段；本文 §2、[ARCHITECTURE §13](ARCHITECTURE.md) |

这些是未在本次修复或运行验证的风险，不声称每项必然已造成故障。对近期验收的阻塞程度和处理优先级需按批准场景评估，不默认要求全面重构。

## 10. User Review Items

- M01–M08 当前编号规划与本文历史映射已确认；继续审核各阶段具体实现方式、职责边界和候选验收场景。版本规则与 v0.1.5 基线已确认，但下一 Release 的版本号、时间及内容未决定。
- 0.1.4B/0.1.4C/0.1.4D.1 的职责及对应已由用户补充；更多历史记录、原始讨论链接和实际验收证据仍可补充，不要求执行 Git 来猜测。
- 在四项 Accepted MVP Goals 不变的前提下，冻结具体交付方式：Boolean 是否必要、正确召回所需的最小检索/上下文、M05–M07 的最小机制与可延期扩展；不把 Embedding、完整 Reflection、Persona Versioning 等自动全量纳入，也不将未满足的核心目标改称可选。
- 延续 PA-ADR-007/012 的未决项：实体机制、Categorical 阈值与奖励、不同 Claim 时间策略、参数校准及长期稳定性。
- 确认验证计划、风险处置与可接受限制。后续实际验收需另行执行并保留证据，文档整理不构成验收通过。

本文保留 [ARCHITECTURE](ARCHITECTURE.md)、[DATA](DATA.md)、[DECISIONS](DECISIONS.md) 的原则及状态区分；核心文档清单见 [ARCHITECTURE §13](ARCHITECTURE.md)。本文件不视为实施、发布或创建 Tag 的批准。
