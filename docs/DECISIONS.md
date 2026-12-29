# Personality Agent — Architecture Decisions

> 整理日期：2026-11-11（Asia/Shanghai）；不是各项决策的历史批准日期。  
> 来源：当前 ARCHITECTURE.md、DATA.md、README.md 及相关源码。未运行测试、程序、数据库操作或 Git 操作；未新增运行验证结论。
> 定向修订依据：用户审核补充的历史设计确认，仅用于 PA-ADR-007/012 的已确认范围；不是通过源码验证历史决策过程，也不构成参数校准或测试通过记录。

## 1. Record Policy

本记录保留既有 Design Decision，不把代码行为自动升级为已批准决策。Accepted 表示有明确文档原则或用户审核补充的确认依据；不由此推定原始历史决策日期、批准人、候选方案或测试结果。原始历史讨论链接、批准人和决策日期未提供的部分仍待补充，不作推测。

PA-ADR-007/012 的 Accepted 范围另有本次用户审核补充作为历史确认依据；其具体未决机制仍保留 Needs Confirmation，不因条目主状态改变而视为已获批准。

| Status | 含义 |
|---|---|
| Accepted | 有明确文档原则或用户审核确认依据；接受范围以 Decision 字段为限 |
| Proposed | 明确提出但尚未接受的方案；本次未自行提出新方案 |
| Superseded | 有证据被后续决策替代；本次没有此类证据，不标记任何条目为已取代 |
| Needs Confirmation | 现有资料不足以证明长期方案或历史取舍已经获批 |

Implementation Status 与上述 Status 独立：Implemented 表示该条限定范围在源码存在；Partial 表示仅部分落实；Planned 表示尚无对应机制。它们均不代表 Verified。

Rationale 仅整理文档或用户明确提供的理由；缺失处明确待补。Trade-offs 是静态可观察的代价、边界或待讨论问题，不表示历史上已比较并接受过这些代价。算法参数、SQLite、同步 CLI、查询上限、手动重算等实现事实不能仅凭存在就称为长期决策。

## 2. Decision Index

| Decision ID | 议题 | Status | Implementation Status |
|---|---|---|---|
| PA-ADR-001 | Stateful Agent 与状态连续性 | Accepted | Partial |
| PA-ADR-002 | Event 与来源因果追踪 | Accepted | Partial |
| PA-ADR-003 | Memory、ClaimEvidence、CurrentBelief 分层 | Accepted | Partial |
| PA-ADR-004 | LLM 语义分析与 Python 聚合分工 | Accepted | Implemented |
| PA-ADR-005 | 独立根因去重与重复强化控制 | Accepted | Partial |
| PA-ADR-006 | Memory 保留与遗忘权重 | Accepted | Partial |
| PA-ADR-007 | 第三方延迟解析与 Entity Layer | Accepted（核心原则）；具体机制 Needs Confirmation | Partial；Entity Layer Planned |
| PA-ADR-008 | State、Relationship、Persona 分离 | Accepted | Partial |
| PA-ADR-009 | 人格更新防自激 | Accepted | Planned |
| PA-ADR-010 | Heartbeat 与 LLM 调用解耦 | Accepted | Planned |
| PA-ADR-011 | MVP 分阶段实施 | Accepted | Partial |
| PA-ADR-012 | 聚合具体策略、参数与校准依据 | Accepted（MVP Baseline）；其余参数与长期策略 Needs Confirmation | Implemented（现有算法，未校准） |

共 12 项 ADR：12 项均有 Accepted 范围，其中 PA-ADR-007/012 同时保留 Needs Confirmation 子项；不表示全部细节已确认，也没有新增 Verified。

## PA-ADR-001 — Stateful Agent 与状态连续性

- **Decision ID：** PA-ADR-001
- **Status：** Accepted
- **Context：** 项目目标要求身份、记忆、关系和人格发展在模型之外持续存在，跨运行维持连续性。
- **Decision：** 将连续性作为显式应用状态存储和更新；遵循“存在感来自状态连续，而不是计算连续”。无需以持续计算本身证明同一 Agent 的存在。
- **Rationale：** README 明确将连续性归于持久状态、记忆、关系、证据等，而非仅靠大型 system prompt 模拟。此处不扩展为已经批准的部署或运行周期方案。
- **Trade-offs：** 当前需维护数据库状态与读写一致性；整条事件链并非单事务。持久化基础不等于已有身份/人格完整模型，也不代表崩溃恢复已验证。为何选定当前存储技术的历史比较待补。
- **Implementation Status：** Partial。Event、State、Relationship、Memory、Claim/Evidence/Belief 有持久化；人格版本与行为闭环未实现。
- **Evidence：** [README：项目介绍与状态连续性原则](../README.md)、[ARCHITECTURE §2](ARCHITECTURE.md)、[DATA §1、§8](DATA.md)、[db/database.py](../db/database.py)。
- **待补充：** 连续性的验收范围，以及是否要求完整事件重放、历史快照或其他恢复语义；当前不替用户选择。

## PA-ADR-002 — Event 统一事件抽象与 Provenance

- **Decision ID：** PA-ADR-002
- **Status：** Accepted
- **Context：** 长期行为依据可能来自用户消息、Agent 输出、工具、反思或系统触发，需知道信息从何而来。
- **Decision：** 使用统一 Event 抽象及 event_id、root_cause_id、causal_parent_id 等字段，向 MemorySource 和 ClaimEvidence 保留来源；未来多源事件沿用此原则。
- **Rationale：** 旧版 README 的 Provenance Principle 明确要求影响长期行为的信息最终可追溯到证据，并以共享根事件约束派生内容重复计数；该历史原则保留在当前 ARCHITECTURE §5、§12。
- **Trade-offs：** 当前 root 与父事件无外键，传播正确性依赖应用；一个字符串 root 不等于完整因果图。多来源合并和 root 选择规则未定，不将当前单根路径认定为永久限制。
- **Implementation Status：** Partial。Event→MemorySource→Evidence 的 ID/root 传递存在；普通输入各为新根，多源 Event 生产和跨事件因果链未接入。
- **Evidence：** [README：项目介绍中的来源与 root 原则](../README.md)、[ARCHITECTURE §5、§12](ARCHITECTURE.md)、[DATA §5](DATA.md)、[models/event.py](../models/event.py)、[memory/engine.py](../memory/engine.py)、[claim/engine.py](../claim/engine.py)。
- **待补充：** 多父事件、多根因、外部来源和因果纠错的历史决策；不能由字段形状推断最终方案。

## PA-ADR-003 — 历史证据、语义槽与当前信念分层

- **Decision ID：** PA-ADR-003
- **Status：** Accepted
- **Context：** 原始陈述、同一属性的不同历史证据与当前聚合结论具有不同语义。
- **Decision：** Memory 保留历史陈述及其语境；Claim 表示可复用语义槽；ClaimEvidence 连接 Memory 与槽并保存证据值、标签和关系；CurrentBelief 是证据驱动、可重建的派生结果，不等于客观事实。
- **Rationale：** ARCHITECTURE 明确区分证据依据和派生状态，并要求 Belief 可复现、可重建；这也是本条 Accepted 的依据。Claim 槽具体字段与命名是当前实现，不意味着每个字段已获独立长期批准。
- **Trade-offs：** 多层记录带来关联与快照一致性负担。Belief 覆盖保存，没有历史表或完整复算快照；从 Memory 重跑 LLM 建 Claim 不等于从既有 Evidence 重算。完整历史可复现仍有缺口。
- **Implementation Status：** Partial。四层结构与 scalar/categorical 重算存在；boolean/unstructured、完整复算条件记录和全量入口未完成。
- **Evidence：** [ARCHITECTURE §6、§7、§9](ARCHITECTURE.md)、[DATA §3.4～3.9、§6](DATA.md)、[models/memory.py](../models/memory.py)、[models/claim.py](../models/claim.py)、[models/claim_evidence.py](../models/claim_evidence.py)、[models/current_belief.py](../models/current_belief.py)。
- **待补充：** 更正历史陈述、Belief 历史留存以及复现指“相同数值”还是更完整审计结果的具体要求。

## PA-ADR-004 — LLM 语义分析与 Python 确定性聚合

- **Decision ID：** PA-ADR-004
- **Status：** Accepted
- **Context：** 从自然语言中提取内容和槽归属，与根据既有结构化证据计算结果是两类任务。
- **Decision：** 当前 Memory/Claim 语义判断交给 LLM，正式来源与 ID 由 Python 注入；最终 scalar/categorical 聚合由确定性 Python 执行，不由 LLM 直接决定最终 Belief。
- **Rationale：** ARCHITECTURE §9 明确指定最终聚合边界；README 将 LLM 定位为推理与语言组件，而非唯一记忆存储。两种 Resolver 的可重算性落实此边界。
- **Trade-offs：** 确定性不能消除 LLM 提取、槽归属、分数和标签的误差；Pydantic 只校验结构与范围。参考时间会影响衰减，不能宣称整条 LLM 流程确定性或已验证。为何选择 DeepSeek、具体 Prompt 与调用参数没有历史批准依据。
- **Implementation Status：** Implemented，限现有 Memory/Claim 语义分析与 scalar/categorical 聚合的分工；不包含未来人格更新规则或所有 Belief 类型。
- **Evidence：** [ARCHITECTURE §8、§9.1](ARCHITECTURE.md)、[DATA §6、§7](DATA.md)、[memory/analyzer.py](../memory/analyzer.py)、[claim/resolver.py](../claim/resolver.py)、[llm/base.py](../llm/base.py)、[belief/scalar_resolver.py](../belief/scalar_resolver.py)、[belief/categorical_resolver.py](../belief/categorical_resolver.py)。
- **待补充：** 语义结果人工纠错与验收标准，未来其他判断是否沿用同一边界。

## PA-ADR-005 — 独立根因去重、防止重复强化

- **Decision ID：** PA-ADR-005
- **Status：** Accepted
- **Context：** 一条用户事件可能经回复、反思等衍生多条记录，不能因此变成多份独立证据。
- **Decision：** 同源记录继承来源 root，同一 Claim 聚合时避免将同 root 重复作为独立支持。接受的是独立性原则，不自动批准“取最大权重”等具体算法为最终方案。
- **Rationale：** 旧版 README 明确以 A→B→C→D 示例说明共享根因只应算一个独立原因；ARCHITECTURE 长期约束继续明确要求避免同源强化。
- **Trade-offs：** 当前按 root 取最大权重会舍去同根其他贡献；root 标记错误将造成误合并或重复计数。各普通用户输入都生成新 root，因此内容重复或相关不等于系统能识别因果独立。多 root Memory 如何计量仍待确认。
- **Implementation Status：** Partial。Evidence 构造按来源 unique root，Belief 按 root 去重已实现；完整来源独立性判断及派生事件传播未实现。Evidence UQ 与算法去重是不同约束。
- **Evidence：** [README：项目介绍中的同源强化约束](../README.md)、[ARCHITECTURE §9.2、§12](ARCHITECTURE.md)、[DATA §5](DATA.md)、[claim/engine.py](../claim/engine.py)、[belief/scalar_resolver.py：deduplicate_by_root](../belief/scalar_resolver.py)。
- **待补充：** 独立事件定义、并列处理和同根内部冲突的历史取舍；数值策略见 PA-ADR-012。

## PA-ADR-006 — 长期 Memory 保留与遗忘权重

- **Decision ID：** PA-ADR-006
- **Status：** Accepted
- **Context：** 偏好、目标和可用信息会随时间变化，但历史证据与当前影响力不能混同。
- **Decision：** 不因权重下降直接删除或改写原始 Memory；允许通过权重、有效期与检索优先级表现遗忘。具体策略与参数尚未最终确定。
- **Rationale：** ARCHITECTURE §6 和 DATA §1 明确保留历史证据及其来源，并区分 Memory 与 CurrentBelief 的职责。
- **Trade-offs：** 长期保留带来存储与后续检索管理负担；数据删除、更正和保留期限并未由本原则完整定义。不能将“权重下降不删除”扩大为任何情形绝不删除的决定。
- **Implementation Status：** Partial。无 Memory 语义更新流程，有 Belief 时间衰减；Memory 的有效期、访问统计和检索遗忘机制未运行。Belief 衰减不等于完整 Memory 遗忘。
- **Evidence：** [ARCHITECTURE §6、§9.2](ARCHITECTURE.md)、[DATA §1、§3.4、§10](DATA.md)、[models/memory.py](../models/memory.py)、[belief/temporal.py](../belief/temporal.py)。
- **待补充：** 删除/更正例外、有效期含义、检索权重策略及其历史讨论；90 天等参数见 PA-ADR-012。

## PA-ADR-007 — 第三方延迟解析与未来 Entity Layer

- **Decision ID：** PA-ADR-007
- **Status：** Accepted（核心原则）；具体机制 Needs Confirmation。
- **Context：** Memory 内容可以关于第三方或未知主体，不能仅因消息来自用户就绑定到用户自身。
- **Decision（Accepted）：** 未解析第三方信息可以先保留在 Memory 中，不应强制绑定到用户或其他实体。未来 Entity Layer 计划区分 Resolved Third Party、Unresolved Third Party、Generic Unknown；接受该分类方向，不表示具体实现已完成或底层枚举、数据结构已确定。
- **Decision（Needs Confirmation）：** 实体 ID、别名合并、重绑定及 deferred 自动重试等机制尚未确定。当前 subject_id=None 与 CLI deferred 日志仅是实现事实，不作为最终实体解析或队列方案。
- **Rationale：** 本次用户审核补充确认上述保留、非强制绑定及三类实体区分原则；Analyzer Prompt 的主体区分与之方向一致。当前 deferred 日志机制为何选用、比较过哪些替代方案的历史理由仍待补，不由源码反推。
- **Trade-offs：** third_party/unknown 转换后失去结构化区别；即时路径无日志，补处理写 deferred 后不再被未处理查询选中。没有自动重试、实体补全或重绑定流程，不能称为已批准的延迟队列设计。
- **Implementation Status：** Partial。主体为空的保存/跳过/deferred 分支已实现；Entity Layer 及上述三类的具体实现为 Planned，当前 third_party/unknown 字段不等于已落实未来分类。
- **Evidence：** 本次用户审核补充（历史原则确认，非源码验证历史过程）；[ARCHITECTURE §6、§7、§12](ARCHITECTURE.md)、[DATA §4、§5、§8](DATA.md)、[models/memory_candidate.py](../models/memory_candidate.py)、[memory/engine.py](../memory/engine.py)、[app/main.py：resolve_existing_memories](../app/main.py)、[db/database.py：get_unresolved_memories](../db/database.py)。
- **待补充：** 实体标识、别名/合并、重绑定、deferred 自动重试及重入条件、历史方案比较；保留和非强制绑定的核心原则已确认，不再整体列为待确认。

## PA-ADR-008 — State、Relationship、Persona 分离

- **Decision ID：** PA-ADR-008
- **Status：** Accepted
- **Context：** 短期情绪变化与长期关系判断并非同一概念，二者也不等于稳定人格。
- **Decision：** 分离短期 AgentState、按主体的 Relationship 和未来 Persona；不把一次短期状态波动直接等同于长期关系或人格变化。
- **Rationale：** 旧版 README 明确 State != Personality、Agent State != Relationship，并举暂时失望不必永久降低信任的例子；当前 README 保留状态分离原则，ARCHITECTURE 将三者分离标为 Design Decision。
- **Trade-offs：** 分离后仍需未来定义状态间如何共同影响行为；当前无 Persona 数据模型，也没有回复选择接口，不能从模块分离推断耦合政策已经确定。各状态数值增减的校准依据未提供。
- **Implementation Status：** Partial。State/Relationship 模型、独立引擎和存储已存在；Persona 及行为耦合为 Planned。
- **Evidence：** [README：项目介绍中的状态分离原则](../README.md)、[ROADMAP §6：历史 0.1.2、0.1.3 映射](ROADMAP.md)、[ARCHITECTURE §10](ARCHITECTURE.md)、[DATA §1、§3.2、§3.3](DATA.md)、[state/engine.py](../state/engine.py)、[relationship/engine.py](../relationship/engine.py)。
- **待补充：** Persona 维度与版本、跨状态影响边界、关系变化触发规则；不将当前简单互动加分认定为长期模型。

## PA-ADR-009 — 人格更新防自激

- **Decision ID：** PA-ADR-009
- **Status：** Accepted
- **Context：** 自生成回复或反思若被递归当成独立事实，可能强化并非来自外部经验的偏差。
- **Decision：** Agent 自生成内容不能无条件强化自身人格或信念；人格更新必须经过来源、因果和证据约束。
- **Rationale：** README 将 evidence-controlled personality evolution without self-reinforcing drift 列为目标；ARCHITECTURE §12 明确上述规则。
- **Trade-offs：** 接受约束不等于确定具体准入条件、阈值、更新频率或回滚机制。限制自生成信息可能影响反思内容的使用方式，但应如何平衡没有历史结论，待讨论。
- **Implementation Status：** Planned，指人格更新防自激机制本身。已有 root 和 Belief 去重是基础，不代表人格 Evidence Filter 已实现。Memory 可表达 self_generated，但当前候选仅允许 user_claim/inference，也没有人格更新入口。
- **Evidence：** [README：MVP Goals 与项目介绍中的来源原则](../README.md)、[ARCHITECTURE §12](ARCHITECTURE.md)、[DATA §1、§10](DATA.md)、[models/memory.py](../models/memory.py)、[models/memory_candidate.py](../models/memory_candidate.py)。
- **待补充：** Personality Evidence Filter/Evidence Gate 是否指同一组件，准入证据、审计、版本与撤销规则；本次不替用户统一命名或确定机制。

## PA-ADR-010 — Heartbeat 与 LLM 调用解耦

- **Decision ID：** PA-ADR-010
- **Status：** Accepted
- **Context：** 未来系统触发和调度需要与具体语义分析调用区分。
- **Decision：** Heartbeat 是状态调度机制，触发不等于每次都调用 LLM。
- **Rationale：** ARCHITECTURE §12 明确给出该原则；更具体的成本、延迟、能耗或调度实验理由未记载，不能补写为历史结论。
- **Trade-offs：** 调度事件与是否调用 LLM 的边界需后续定义；频率、触发条件、状态恢复或过期计算是否归属 Heartbeat 均未确定。
- **Implementation Status：** Planned。README/ARCHITECTURE 列出 Heartbeat，但无 Scheduler 或事件生成路径；Event 能表达类型不等于已接入。
- **Evidence：** [ARCHITECTURE §5、§12](ARCHITECTURE.md)、[README：当前进度与版本](../README.md)、[DATA §10](DATA.md)、[models/event.py](../models/event.py)、[app/main.py](../app/main.py)。
- **待补充：** 调度职责、LLM 调用政策、停止/恢复行为及历史讨论，不预设最终方案。

## PA-ADR-011 — MVP 分阶段实施

- **Decision ID：** PA-ADR-011
- **Status：** Accepted
- **Context：** 目标架构包括上下文、行为、反思、人格与调度，当前只完成部分基础设施。
- **Decision：** 逐步建设和验证状态、记忆、关系、证据与信念，不一次实现完整目标架构；明确区分 Implemented、Verified、Planned 与设计承诺。
- **Rationale：** 旧版 README 明确说明组件增量加入而非一次完成；当前 ROADMAP 延续分阶段规划，ARCHITECTURE §2、§12、§13 保留范围及验证标准。
- **Trade-offs：** 阶段内存在手动命令、未接入字段与不完整闭环；不能把这些临时限制当作最终承诺。M01–M08 编号规划已确认，具体开发优先级、验收场景和上线时间仍待审核。
- **Implementation Status：** Partial。基础模块与 CLI 已有，完整行为闭环未实现；测试文件存在不证明阶段已验收。
- **Evidence：** [README：当前进度与版本](../README.md)、[ROADMAP §4～6：阶段规划与历史映射](ROADMAP.md)、[ARCHITECTURE §2、§12、§13](ARCHITECTURE.md)、[DATA §11](DATA.md)、[app/main.py](../app/main.py)。
- **待补充：** [ROADMAP §3～6](ROADMAP.md) 已记录用户确认的四项 Accepted MVP Goals、M01–M08 编号规划与历史映射；现有单元执行记录见 ROADMAP §7，未覆盖能力的实现与阶段验收证据仍待补充，README 项目概览不替代实际验收记录。

## PA-ADR-012 — 聚合具体策略、参数与校准依据

- **Decision ID：** PA-ADR-012
- **Status：** Accepted（MVP Baseline）；其余参数与长期策略 Needs Confirmation。
- **Context：** 代码已选择具体权重、时间衰减、状态阈值及 root 内贡献选择规则，但存在实现不等于已批准长期方案。
- **Decision（Accepted / MVP Baseline）：** Evidence 权重综合 statement_strength、confidence 和 temporal_weight；默认时间半衰期为 90 天；通过独立 root 去重；Scalar Resolver 对符合条件的最新独立证据给予 15% 权重奖励；Belief 允许 uncertain、mixed 等非确定状态。这些是本次用户确认已采用的 MVP 设计，不是参数校准完成或长期稳定性承诺。
- **Decision（Needs Confirmation）：** Categorical Resolver 的具体阈值、不同 Claim 类型的时间策略、参数校准及长期稳定性仍未确定。Scalar 的 15% 奖励确认不自动扩展为 Categorical 奖励策略获批；同 root 取最大、具体状态阈值等未被本次明确确认的细节也不升级为最终决策。
- **当前实现说明：** 源码使用强度/100×两项置信度×时间权重、同 root 取最大，两类 Resolver 复用最新贡献×1.15；preference 和 current goal 默认 90 天半衰期；scalar 使用加权均值与一致性，categorical 使用标签份额，状态使用 0.35/0.60、类别份额 0.70、近似平局差 0.05 等规则。该说明区分已确认基线与其余实现细节，不代表全部获批。
- **Rationale：** 本次用户审核补充是上述 MVP Baseline 的历史确认依据；源码仅说明对应实现及规则，不能验证历史批准过程。具体数值为何选定、替代方案比较及校准证据仍待补，不能反推实验已完成。
- **Trade-offs：** 最新奖励和时间衰减可能同时偏向新证据；最大权重去重舍弃同根冲突；stance 不参与聚合；零权重与缺失 root 在两类 Resolver 中处理不同。这些是观察到的边界，不是已获接受的取舍。
- **Implementation Status：** Implemented，仅指 MVP 基线及源码现有算法；没有本次运行验证或参数校准完成结论，也不表示其他 Belief 类型支持完成。
- **Evidence：** 本次用户审核补充（MVP Baseline 历史确认，非源码验证历史过程）；[ARCHITECTURE §9](ARCHITECTURE.md)、[DATA §6](DATA.md)、[belief/scalar_resolver.py](../belief/scalar_resolver.py)、[belief/categorical_resolver.py](../belief/categorical_resolver.py)、[belief/temporal.py](../belief/temporal.py)。
- **待补充：** 已确认数值的选取理由与参数来源、置信度含义及校准标准、Categorical 具体阈值与奖励策略、不同 Claim 类型（含 historical/future preference）的时间策略、根因冲突处理，以及现有版本号对应的长期稳定性承诺。

## 3. Potential Tensions & Open Questions

以下未认定为已批准原则之间的确定矛盾，也不自动生成新决策或实施任务。

| 项目 | 现有张力 / 待确认问题 | 依据 |
|---|---|---|
| 可重建与复现 | CLI 未固定 now、限制最近 50 条、覆盖当前结果且无完整快照；“能重算”不等于能复现任意历史时刻 | PA-ADR-003/004；[DATA §6](DATA.md) |
| 防重复强化与 root 生产 | 当前每次用户输入独立 root，派生事件链尚未生产；去重不能证明真实因果独立 | PA-ADR-002/005；[models/event.py](../models/event.py) |
| 延迟解析与 deferred | 写日志后不再进入未处理查询；“延迟”不意味着未来自动重入 | PA-ADR-007；[db/database.py](../db/database.py) |
| 历史保留与更新语义 | 旧版 README 提出的未来 Memory revision with provenance 与 append-only 原则如何兼容未定义；不应擅自解释为原地改写或宣布被取代 | PA-ADR-006；历史表述保留于本行，[ARCHITECTURE §6](ARCHITECTURE.md) |
| 独立于模型的连续性与启动耦合 | 当前 CLI 配置失败即退出，状态查询也依赖客户端成功构造；这是运行入口限制，不证明持久状态必须依赖远端模型 | PA-ADR-001/004；[app/main.py](../app/main.py) |
| 时间策略表述 | temporal.py 注释提到 future 暂不做过期，但 preference 分支不区分模式仍衰减；衰减与过期不是同一概念，预期语义待确认 | PA-ADR-012；[belief/temporal.py](../belief/temporal.py) |
| 文档时效性 | README 已更新；源码、设计原则、阶段验证记录仍需分别核对，项目概览不能代替验收证据 | [ARCHITECTURE §13](ARCHITECTURE.md)、[ROADMAP §7](ROADMAP.md) |

SQLite、同步单进程、默认用户、50 条查询上限、手动 Belief 重算、局部事务和轻量补列目前仅作为实现事实。没有足够依据将其写成长期 Accepted，亦不因本次整理认定要更换它们。

## 4. Historical Evidence To Add

后续取得历史聊天或设计记录后，按 Decision ID 补充：原始讨论链接/摘录、明确批准范围、真实日期和参与人、比较过的替代方案、实际给出的理由与取舍、验收或校准证据。缺少这些材料时保持待补，不反推历史。

已有原则的细化问题可以保持未决，而无需撤销 Accepted 原则；PA-ADR-007 的核心原则、PA-ADR-012 的 MVP Baseline 已由本次用户审核补充确认，二者正文列出的具体机制、参数与长期策略仍需进一步确认。原始历史讨论链接和取舍理由仍可后续补充，不影响本次明确确认的范围。若未来有真实替代决策，记录关联 ID 和替代依据后再标记 Superseded。

同时保留 ARCHITECTURE 已列的研发约定：稳定数据结构和接口修改需批准、新功能需对应测试与边界验证、状态标记需有证据。这些是已有约定，不构成本次对其他文件的修改或功能开发授权。
