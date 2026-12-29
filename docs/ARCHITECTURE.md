# Personality Agent — System Architecture

> Status: MVP / Active Development  
> Review date: 2026-11-11（Asia/Shanghai）  
> 草稿提供的历史基线：`main` @ `5bc269c`。本次未执行 Git 操作，未核验该提交与工作区的对应关系；当前实现以本次读取的工作区源码为准。  
> 用户后续确认的正式 Release 基线为 `v0.1.5` → `e817a8b`；`main / 5bc269c` 为含后续 Categorical 开发成果的开发线信息，不等同于该 Tag 的功能范围。版本与 M01–M08 规划见 [ROADMAP §1～4](ROADMAP.md)。
> 审查方式：静态源码核对；未运行程序、测试、迁移或远端 LLM 请求。

## 1. Status Definitions

| 标记 | 含义 |
|---|---|
| Implemented | 源码中存在实现；不等于运行通过或已接入所有路径 |
| Verified | 有限定范围的实际测试执行及结果证据；当前基线见 ROADMAP §7 |
| Planned | 尚未实现或尚未接入的目标能力 |
| Design Decision | 用户草稿提供的长期设计原则或历史约定；源码不能证明其历史决策过程 |

以下当前实现章节描述 Implemented 能力；Scalar、Categorical、Temporal 现有共 24 项单元测试范围已 Verified，M04 为 Partially Verified，执行记录见 [ROADMAP §7](ROADMAP.md)。其余未覆盖能力不因此标为 Verified，测试文件存在本身也不构成通过证据。

## 2. Project Overview

**Design Decision：** 项目目标是构建 Stateful、Reflective、Personality-Evolving LLM Agent，实现持续内部状态、可追溯长期记忆、可聚合且可重建的当前信念、持续关系状态、受经验约束且避免自激漂移的人格演化，以及由这些状态共同影响的行为。

**核心原则：存在感来自状态连续，而不是计算连续。**

当前 MVP 是单进程、同步 Python CLI，由 [app/main.py](../app/main.py) 编排，使用 SQLite 持久化，通过 DeepSeek 进行 Memory 和 Claim 语义分析。Reflection、Personality Evolution 和完整对话生成闭环尚未实现；程序主要输出保存结果及调试信息。

四项 Accepted MVP Goals 为状态连续性、长期记忆正确召回、RelationshipState 影响实际行为、人格更新防自激漂移；目标已接受不等于实现或验收完成，具体场景与扩展机制边界见 [ROADMAP §3](ROADMAP.md)。

[pyproject.toml](../pyproject.toml) 要求 Python >=3.13，声明 httpx、pydantic、pytest、python-dotenv、sqlalchemy。实际数据库实现使用标准库 sqlite3，没有使用 SQLAlchemy。uv 是锁文件和 README 所体现的开发工具。

## 3. Source Structure & Responsibilities

当前目录包括 app、belief、claim、db、llm、memory、models、relationship、state、tests、data、docs；各 Python 包的 `__init__.py` 为空。根目录包含 AGENTS.md、README.md、pyproject.toml、uv.lock 和环境配置文件。data 中存在本地数据库，本次未读取业务数据；docs 包含五份核心研发文档，见 §13。

| Source | 当前职责 / 主要接口 |
|---|---|
| [app/main.py](../app/main.py) | main、CLI 命令、process_memory、process_claim、Belief 批处理和展示；固定 USER_ID=user_001 |
| [models/event.py](../models/event.py) | Event；生成 ID 和默认 root |
| [models/state.py](../models/state.py) | AgentState 短期状态 |
| [models/relationship.py](../models/relationship.py) | RelationshipState 主体关系状态 |
| [models/memory_candidate.py](../models/memory_candidate.py) | MemoryCandidate、MemoryAnalysisResult，枚举别名归一化 |
| [models/memory.py](../models/memory.py) | 正式 Memory，含评分、时间、模态、访问字段 |
| [models/memory_source.py](../models/memory_source.py) | Memory 与 Event/root 的来源关联 |
| [models/claim.py](../models/claim.py) | 语义槽、Claim 类型、时态、value_type 和状态 |
| [models/claim_resolution.py](../models/claim_resolution.py) | create/link/skip 决策结果与条件字段校验 |
| [models/claim_evidence.py](../models/claim_evidence.py) | Memory 对 Claim 的证据、值/标签、强度和置信度 |
| [models/current_belief.py](../models/current_belief.py) | 派生值、状态、计数、计算时间和版本 |
| [state/engine.py](../state/engine.py) | apply_event_to_state(State, Event) → 新 State |
| [relationship/engine.py](../relationship/engine.py) | apply_event_to_relationship(Relationship, Event) → 新 Relationship |
| [memory/analyzer.py](../memory/analyzer.py) | analyze_event_memory(Event, Client) → MemoryAnalysisResult |
| [memory/engine.py](../memory/engine.py) | create_memory_from_candidate → (Memory, MemorySource)；底层 create_memory_from_event |
| [claim/resolver.py](../claim/resolver.py) | resolve_memory_claim(Memory, existing_claims, Client) → ClaimResolutionResult |
| [claim/engine.py](../claim/engine.py) | process_memory_claim → (Claim 或 None, Evidence 列表, Resolution)，包含数据库读写 |
| [belief/scalar_resolver.py](../belief/scalar_resolver.py) | scalar 聚合及共享权重、root 去重、recency、置信度函数 |
| [belief/categorical_resolver.py](../belief/categorical_resolver.py) | categorical 聚合，复用 scalar 模块共享函数 |
| [belief/temporal.py](../belief/temporal.py) | UTC、证据年龄、指数衰减和启用策略 |
| [llm/base.py](../llm/base.py) | LLMClient Protocol：generate_json(messages: list[dict]) → str |
| [llm/factory.py](../llm/factory.py) | create_llm_client；仅支持 deepseek |
| [llm/deepseek.py](../llm/deepseek.py) | 同步 HTTP Provider 适配 |
| [db/database.py](../db/database.py) | 全部 SQLite 读写、初始化和轻量迁移 |
| [db/schema.sql](../db/schema.sql) | 九张表、索引与约束 |
| tests/ | scalar、categorical、temporal 现有 24 项单元测试已通过；记录见 ROADMAP §7 |

依赖方向：

```text
app → db / state / relationship / memory / claim / belief / llm.factory
db → models
state / relationship / memory.engine → models
memory.analyzer / claim.resolver → llm.base + models
claim.engine → db + claim.resolver + models
belief.categorical_resolver → belief.scalar_resolver → belief.temporal
belief resolvers → models.current_belief
llm.factory → llm.deepseek
```

Memory Engine 不调用数据库或 LLM，Analyzer 不直接保存。Claim Engine 包含持久化，Belief Resolver 只计算，由 app 保存。没有独立应用服务层、Repository 抽象或统一 Resolver 注册表。数据库查询混合返回模型与 dict；这是结构描述，不是重构建议。

## 4. Runtime Pipeline

依据：[app/main.py](../app/main.py)。启动依次初始化数据库、加载/创建 State、加载/创建 user_001 的关系、创建 LLM 客户端，再进入输入循环。LLM 配置失败会退出，不能进入只读命令；客户端构造不验证远端可用性。

```text
普通用户输入
  → strip；空输入跳过；已识别命令走独立分支
  → 创建并保存 Event
  → 更新并保存 AgentState
  → 更新并保存 RelationshipState
  → Memory Analyzer（LLM）
      → 不值得记忆：结束
      → 0～5 条 MemoryCandidate，逐条转换并保存 Memory + MemorySource
          → 无 subject_id：CLI 跳过 Claim 处理
          → 有 subject_id：Claim Resolver（LLM）
              → skip：仅写处理日志
              → create：保存新 Claim + ClaimEvidence，随后写日志
              → link：向已有 Claim 追加 Evidence，随后写日志

另行执行 /resolve-beliefs
  → 读取 Claim / Evidence
  → scalar、categorical 本地聚合
  → 保存 CurrentBelief
```

State、Relationship、Memory 基于同一 Event，彼此不派生；上述步骤顺序执行，并非并行。新 Evidence 不自动刷新或标记已有 Belief 过期，时间流逝也不触发自动重算。未知命令字符串作为普通消息处理。

| CLI | 行为 |
|---|---|
| /history | 最近 5 条 Event |
| /state、/relationship | 当前内存状态对象 |
| /memories | 最近 10 条 Memory |
| /claims | user_001 最近最多 50 条 Claim 及证据 |
| /resolve-claims | 最早创建的最多 50 条无处理日志 Memory |
| /resolve-beliefs | 先 scalar 后 categorical；各自查询最近 50 条 Claim，再按类型筛选 |
| /beliefs | 最近计算的最多 100 条 Belief，查询本身不按主体过滤 |
| /reset-claims | 清空 Belief、Evidence、Claim、resolution log；保留 Event、Memory、来源 |
| /exit | 退出 |

create_test_belief() 是硬编码示例，命令分支已注释。数据库 get_current_belief()、clear_current_beliefs() 未接入 CLI。

## 5. Event & Provenance

依据：[models/event.py](../models/event.py)、[app/main.py](../app/main.py)、[models/memory_source.py](../models/memory_source.py)。

Event 存储 event_id、root_cause_id、causal_parent_id、event_type、source、actor_id、content、timestamp、epistemic_status、confidence、scope、metadata。ID 由 Python 生成，缺省 root 为自身 event_id。

普通输入固定 event_type=user_message、source=user、actor_id=user_001、epistemic_status=user_claim、confidence=1.0、scope=relationship:user_001。每条输入是新根事件，当前没有跨事件因果链构造。

MemorySource 连接 Memory、来源 Event 和 root；ClaimEvidence 继续保存 Memory ID 与 root。**Design Decision：** Event 作为多源统一抽象，未来接收 Agent 输出、工具结果、系统触发；这些事件生产和调度当前为 Planned。

## 6. Memory Layer

依据：[memory/analyzer.py](../memory/analyzer.py)、[memory/engine.py](../memory/engine.py)、[models/memory_candidate.py](../models/memory_candidate.py)。

Analyzer 发送当前 Event 的 event_type、source、actor_id、content、timestamp、epistemic_status，没有历史对话、Memory、State、Relationship 或 Belief 上下文。返回 JSON 后执行 json.loads 和 Pydantic 校验。memory_worthy=false 时清空候选；true 也允许空列表；最多五条候选。

候选包含类型、subject_kind、内容、epistemic_status、confidence、importance、future_utility、relationship_relevance、statement_strength、temporal_scope、modality、fact_status。部分时间/模态/事实状态别名会归一化；没有额外分数入库阈值。

正式记忆类型为 episodic、semantic、relationship。subject_kind=user 映射到 event.actor_id；third_party/unknown 映射到 None，不建立第三方实体。observed_at 取 Event 时间，不解析语言中的实际发生日期。每条候选创建一个 direct 来源，contribution_weight=1.0；来源 ID/root 由 Python 注入。

**Design Decision（保留用户草稿的长期约定）：** 原始记忆历史不应因权重下降而直接删除；可以用权重、有效期、检索优先级表现遗忘；必须保留来源和因果；Memory 与 CurrentBelief 职责不同。

当前无完整相关记忆检索、Embedding、合并、巩固或遗忘流程，只有近期列表及 ID 查询。valid_from/valid_until 在普通转换中不填充，也无有效期执行；access_count/last_accessed_at 无访问更新流程。append-only 是设计约定和无语义更新接口的当前行为，不是数据库禁止 UPDATE 的保证。Belief 时间衰减不代表 Memory 已有遗忘系统。

## 7. Claim & Evidence Layer

依据：[claim/engine.py](../claim/engine.py)、[claim/resolver.py](../claim/resolver.py)、[models/claim_resolution.py](../models/claim_resolution.py)。

Claim 是可接收多条 Memory 证据的语义属性槽，具体数值/类别属于 Evidence。Resolver 仅返回 create/link/skip。Engine 查询同主体最近创建的最多 50 条 Claim，不按 active 状态筛选；一次解析最多选择一个槽。

create 由 Python 生成 Claim ID，status 固定 active；link 检查 Claim 存在且主体一致；create/link 必须有来源，按 unique root 创建 Evidence，复制 Memory 强度、置信度和 observed_at，并加入 LLM 的 stance、relation_confidence、evidence_value、evidence_label。没有 Claim 状态转换流程。

无主体 Memory 即时路径直接跳过，不写日志；/resolve-claims 才标记 deferred。deferred 是 CLI 日志动作，不是 Resolver 返回动作，也不意味着自动重试：待处理查询排除任何已有日志的 Memory。

Claim value_type 声明 scalar、categorical、boolean、unstructured，仅前两种有聚合实现。已有 Claim 的 LLM payload 不包含 value_type、Evidence、CurrentBelief。结果模型检查 create/link 必要字段，但不按类型强制要求数值/标签。槽语义去重依赖 LLM，没有数据库语义唯一约束。

## 8. LLM Client

依据：[llm/base.py](../llm/base.py)、[llm/factory.py](../llm/factory.py)、[llm/deepseek.py](../llm/deepseek.py)。

同一 LLMClient 实例注入 Memory Analyzer 和 Claim Resolver。Provider 负责 HTTP 及响应内容读取，业务模块负责 JSON 与模型校验。每条普通消息一次 Analyzer，每条成功保存且有主体的 Memory 再一次 Resolver，正常最多六次串行请求。Belief 不调用 LLM。

DeepSeek 同步调用 /chat/completions，response_format=json_object、temperature=0.1、max_tokens=2000、timeout=60 秒。配置为 LLM_PROVIDER、LLM_MODEL、DEEPSEEK_API_KEY、DEEPSEEK_BASE_URL；仅 deepseek 已实现，无异步、流式、重试或 Provider 切换恢复。

最小推断、避免过度泛化、区分计划与事实等主要是 Prompt 约束，结构校验不证明语义真实性。Claim Prompt 部分 JSON 示例缺逗号，实际影响未测试。其他 Provider 只是抽象扩展空间，不能视为已支持。

## 9. CurrentBelief & Algorithms

### 9.1 Source of Truth

**Design Decision：** Memory / ClaimEvidence 是信念计算的证据依据，CurrentBelief 是可重建派生状态；证据可能是用户陈述或推断，不等于已核实的客观事实。最终聚合由确定性 Python 执行，不由 LLM 直接决定。当前 scalar/categorical 遵循此划分，但其槽、值、标签、置信度仍受 LLM 输出影响。

依据：[models/current_belief.py](../models/current_belief.py)、[belief/scalar_resolver.py](../belief/scalar_resolver.py)、[belief/categorical_resolver.py](../belief/categorical_resolver.py)。两种 Resolver 输入 Claim dict、Evidence dict 列表及可选 now，返回 (CurrentBelief, contributions)，resolver_version 均为 belief_v0.1。

### 9.2 Weight, Deduplication & Time

```text
weight = statement_strength/100 × memory_confidence
         × relation_confidence × temporal_weight
evidence_confidence = 1 - Π(1 - clamp(weight_i, 0, 1))
```

先按 root 保留基础有效权重最大的一条，平局保留先遇到者；再做 recency。至少两条独立贡献、时间全部已知且不全相同，最新时间戳对应的所有贡献乘 1.15。加权平均/类别分数使用奖励后的权重，可超过 1；置信度乘积中的单项截断到 [0,1]。

[temporal.py](../belief/temporal.py)：preference 无论 temporal_mode 均衰减；goal 仅 current 衰减，其余组合为 1。默认 temporal_weight=0.5**(age_days/90)。缺时间返回 1，未来时间年龄取零。年龄计算将 naive 时间视为 UTC；recency 的时间比较没有同样统一处理，混合 naive/aware 边界待验证。不能笼统描述为所有 future Claim 都不衰减。

### 9.3 Scalar

仅接受 scalar，忽略 evidence_value=None，去重并奖励后计算：

```text
value = clamp(Σ(w*v)/Σw, -100, 100)
deviation = Σ(w*abs(v-value))/Σw
consistency = clamp(1-min(deviation/100, 1), 0, 1)
confidence = evidence_confidence × consistency
```

无数值贡献返回 None、confidence=0、insufficient。有贡献但总权重为零返回 value=0、consistency=0，不过滤零权重 root。

状态依次判断：零 root → insufficient；单 root 且 confidence<0.35 → insufficient，否则 uncertain；多 root 且 consistency<0.60 → mixed；否则 confidence>=0.60 → resolved；其余 uncertain。

evidence_count 是有数值行数（去重前），independent_root_count 是去重后条数。value 保留三位、confidence 四位，状态使用舍入前值。要求 root_cause_id 键，没有缺失 root 回退。

### 9.4 Categorical

标签 strip、lower，空格/连字符转下划线；不做语义同义词合并。无效/空标签跳过，缺失/空 root 回退 memory:<memory_id>。去重、recency 后过滤 weight<=0。

按 label 累计权重，分数降序、标签字典序排序。winner_share=最高分/总分，confidence=evidence_confidence×winner_share。两类领先占比差<=0.05 时 near_tie，值为 None，否则取第一名。

无正权重贡献 → insufficient；单 root 按 confidence<0.35 分 insufficient/uncertain；多 root 有竞争类别且 winner_share<0.70 → mixed；near_tie → mixed；否则 confidence>=0.60 → resolved，其余 uncertain。confidence 保留四位。

evidence_count 是有效标签行数（去重与零权重过滤前），independent_root_count 是最终正权重贡献数。返回标签不等于一定 resolved。

### 9.5 Limits & Reproducibility

- boolean 只有类型与结果字段，无 Resolver；unstructured 只有类型声明，无专用结果内容字段或 Resolver。
- stance 不改变聚合：contradict 不反转标量，context 不排除，temporal_update 不替换旧证据。
- modality、fact_status、temporal_scope、importance、future_utility、relationship_relevance、来源 contribution_weight 不参与现有聚合。
- 无 Belief 历史表，按 claim_id UPSERT 覆盖当前结果及 belief_id。
- CLI 先查最近 50 条 Claim 再筛类型，不保证全量重算。

**Design Decision：** Belief 必须可复现、可重建。当前函数支持 now；相同数值复算需要固定 Claim、Evidence、算法版本、参考时间及影响平局的输入顺序。CLI 未传 now，衰减随执行时刻变化；新 ID 和 computed_at 也变化，不能保证逐字节相同。当前无完整复算快照机制。

## 10. State & Relationship

依据：[models/state.py](../models/state.py)、[models/relationship.py](../models/relationship.py)、[state/engine.py](../state/engine.py)、[relationship/engine.py](../relationship/engine.py)。

AgentState 包含 mood_valence、energy、social_drive、stress、disappointment。user_message 仅使 social_drive 减 0.03、energy 减 0.01；其余维度只截断范围。

Relationship 要求 user_message 且 actor 匹配 subject：interaction_count 加 1、familiarity 加 0.02、attachment 加 0.005、reciprocity 加 0.005，更新最后互动时间。trust 没有变化规则。引擎复制旧对象并更新、截断，持久化当前快照。

**Design Decision：** 短期 State、长期 Relationship 与 Personality 分离。当前没有语义驱动状态判断，也没有将这些状态接入回复生成或行为选择。数据模型允许多主体关系，当前 CLI 仅使用固定用户。

## 11. Persistence Architecture

依据：[db/schema.sql](../db/schema.sql)、[db/database.py](../db/database.py)。数据库位于 data/personality_agent.db，连接开启 foreign_keys。九张表为 events、agent_state、relationships、memories、memory_sources、claims、claim_evidence、claim_resolution_log、current_beliefs。

agent_state 为 state_id=1 单例；relationships 按 subject_id UPSERT；memory_sources 主键为 (memory_id,event_id)；Evidence 唯一约束为 (claim_id,memory_id,root_cause_id)，区别于 Belief 的跨 Memory root 去重；current_beliefs 对 claim_id 唯一。

Memory+Source、新 Claim+Evidence、一批追加 Evidence、Claim 层重置分别有事务。整条输入链没有单一事务，Claim/Evidence 保存与日志写入也分离；前段提交不会因后段失败回滚。日志写入失败可能导致已保存的 Claim/Evidence 被再次尝试处理，不能宣称端到端幂等。

resolution log 按 memory_id UPSERT，是最近处理标记，不是追加审计历史。轻量迁移仅补 claims.value_type、claim_evidence.evidence_value/evidence_label，无版本化迁移框架。本次未执行迁移，未验证本地库 Schema。

Analyzer 异常由 process_memory 捕获；单候选失败继续下一条；Claim 异常由 process_claim 捕获。主循环只统一捕获 KeyboardInterrupt，不能概括为全阶段自动恢复。Scalar 批处理的证据查询在局部 try 之外，异常隔离也非完全一致。

当前数据库事实以 schema.sql 和 database.py 为准，字段、约束及读写边界的整理见 [DATA.md](DATA.md)。

## 12. Planned Architecture & Historical Decisions

以下来自用户草稿的目标架构，保留为 Planned：Event Gateway 多源接入、Context Builder、Memory Retrieval/Embedding Search、Entity Layer、Behavior Policy、Inner Mind/Reflection、Adaptive Persona、Persona Versioning、Personality Evidence Filter、Heartbeat Scheduler、State/Relationship 与行为耦合。

```text
Event → State / Memory / Relationship → Context Builder
      → Behavior Policy + Persona → Agent Response
      → Event / Feedback → Memory / Reflection → Controlled Persona Update
```

**Design Decision：** Agent 自生成内容不能无条件强化自身人格或信念，必须经过来源与因果约束。当前 root 去重仅提供部分基础，不代表完整 Evidence Filter 已实现。

**Design Decision：** Heartbeat 是状态调度机制，不等于每次触发都调用 LLM；当前没有 Scheduler 实现。

**Design Decision：以下长期约束从用户草稿保留，历史决策过程及执行情况未从源码核验：**

1. 保留 Event 和 Evidence 的 Provenance。
2. 不将 LLM 语义判断直接视为不可验证的最终事实。
3. Belief 聚合必须可复现、可重建。
4. 避免同源证据重复强化。
5. 不未经批准修改稳定数据结构和接口。
6. 新功能必须有对应测试与边界条件验证。
7. 区分当前实现、设计承诺与尚未验证的功能。

## 13. Documentation & Verification Record

**Design Decision：** 六份核心文件均已建立：[AGENTS.md](../AGENTS.md)（仓库协作规范）、[ARCHITECTURE.md](ARCHITECTURE.md)（架构）、[DATA.md](DATA.md)（数据约束）、[DECISIONS.md](DECISIONS.md)（设计决策）、[ROADMAP.md](ROADMAP.md)（里程碑验收）、[PROMPTS.md](PROMPTS.md)（语义提示词）。文档已建立不代表其中 Planned 功能已实现或通过验收。

**验证基线：** 根据 [ROADMAP §7.1～7.2](ROADMAP.md) 的既有实际执行记录，Scalar、Categorical、Temporal 现有共 24 项单元测试已通过，M04 为 Partially Verified。本次文档修订未重新运行测试；下表区分已验证用例与仍待验证范围，不推及完整集成、参数校准或四项 MVP Goals 验收。

| 范围 | 现有证据 | 仍需实际验证 |
|---|---|---|
| Scalar | [test_scalar_belief.py](../tests/test_scalar_belief.py)：现有 7 项用例 Verified | 未覆盖的零权重、root 平局、时间边界 |
| Categorical | [test_categorical_belief.py](../tests/test_categorical_belief.py)：现有 7 项用例 Verified | 未覆盖的阈值边界、零权重、缺 root |
| Temporal | [test_temporal_weight.py](../tests/test_temporal_weight.py)：现有 10 项用例 Verified | 非 current preference、混合时间格式 |
| 数据库 | Schema、事务与 UPSERT 源码 | 新旧库兼容、外键、回滚、重启恢复、日志失败后的重处理 |
| LLM / Claim | HTTP、Prompt 与结构校验源码 | API 兼容性、超时、无效 JSON、跨主体 link、缺值/标签、提取质量 |
| CLI | main 及命令分支 | 全链路、skip/deferred、手动重算、超过 50 条、配置失败 |

README 已更新为当前项目介绍、快速启动和文档导航；实现细节以源码为准，测试基线见 ROADMAP §7。已有测试缓存和本地数据库文件不作为测试通过证据。

后续应随源码变化复核章节。标记 Verified 时需记录实际执行范围、日期、结果与代码基线，不能由局部单元测试推及完整对话或人格演化能力。
