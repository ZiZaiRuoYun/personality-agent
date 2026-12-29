# Personality Agent — Data Model

> Review date: 2026-11-11（Asia/Shanghai）  
> 基于当前工作区源码静态审查；未执行程序、测试、迁移、数据库查询或 Git 操作。未核验本地数据库实际结构及存量数据。  
> Implemented 表示源码存在；Verified 需要实际测试结果，本次无新增 Verified；Planned 表示尚未实现；Design Decision 表示沿用 [ARCHITECTURE.md](ARCHITECTURE.md) 的设计约定。

## 1. Scope & Principles

结构依据为 [db/schema.sql](../db/schema.sql)，读写、序列化、事务及迁移依据为 [db/database.py](../db/database.py)，应用数据校验依据为 models/。这些层的约束不能互相替代。

**Design Decision：** 存在感来自状态连续；短期 State、长期 Relationship 与 Personality 分离；保留 Event/Evidence 来源与因果；Memory 是历史证据，不因后续权重降低而直接改写或删除；CurrentBelief 是可重建的派生状态。用户陈述或推断不等于已核实事实。同源证据不应重复强化；自生成内容需受来源约束，完整 Evidence Filter 尚未实现。

本文只记录现有结构及风险，不提出数据库调整或迁移实施。

## 2. Storage Conventions

数据库路径由 database.py 的项目根目录确定为 `data/personality_agent.db`，使用 sqlite3，row_factory=sqlite3.Row，每次 get_connection 开启 `PRAGMA foreign_keys=ON`。其他连接是否开启外键不由本项目保证。

以下字段表中：NN=SQL 显式 NOT NULL；PK=主键；UQ=唯一约束；“—”=没有声明 SQL DEFAULT，不代表无 Python 默认值。可空列未提供值时可为 NULL；默认值不覆盖显式传入的 NULL。

Schema 没有 STRICT、枚举 CHECK、评分范围 CHECK 或 JSON 有效性 CHECK。除 state_id 的 CHECK 外，业务范围主要由 Python 校验。TEXT PRIMARY KEY 没有显式 NOT NULL；不要将模型必填、PK 唯一与 SQL 显式 NN 混为一谈，直接 SQL 写入 NULL 主键的具体边界列入待验证。

日期在模型中为 datetime，写入时一般 `.isoformat()`；默认工厂使用 UTC-aware 当前时间。Event.created_at 和日志 resolved_at 来自 SQL CURRENT_TIMESTAMP，文本格式与 Python ISO 时间不同。Schema 不校验格式、时区、先后关系。ID 工厂使用 UUID4 hex 加前缀，不是数据库自增或 SQL 默认，也未校验外部传入 ID 的前缀。

## 3. Table Inventory & Fields — Implemented

本节全部来自 [schema.sql](../db/schema.sql)，Python 默认值单列说明。

### 3.1 events — 原始事件

| 字段 | SQL 类型 / 约束 | SQL 默认 | Python 默认或写入说明 |
|---|---|---|---|
| event_id | TEXT PK | — | evt_ + UUID |
| root_cause_id | TEXT NN | — | 模型初始 None，校验后缺省取自身 event_id |
| event_type | TEXT NN | — | 必填 str |
| source | TEXT NN | — | 必填 str |
| actor_id | TEXT，可空 | — | None |
| content | TEXT，可空 | — | None |
| timestamp | TEXT NN | — | UTC now |
| causal_parent_id | TEXT，可空 | — | None |
| epistemic_status | TEXT NN | — | observation |
| confidence | REAL NN | — | 1.0；Event 模型未限定 [0,1] |
| scope | TEXT NN | — | global |
| metadata_json | TEXT NN | '{}' | Event.metadata 默认空 dict，经 json.dumps 写入 |
| created_at | TEXT NN | CURRENT_TIMESTAMP | 无 Event 模型字段，INSERT 不传该列 |

无外键；root 和 causal_parent 并不由 SQL 保证指向 events。来源：[models/event.py](../models/event.py)。

### 3.2 agent_state — Agent 当前状态单例

| 字段 | SQL 类型 / 约束 | SQL 默认 | AgentState 默认 / 校验 |
|---|---|---|---|
| state_id | INTEGER PK，CHECK(state_id=1) | — | 模型无此字段，保存函数固定写 1 |
| mood_valence | REAL NN | — | 0.0，[-1,1] |
| energy | REAL NN | — | 0.7，[0,1] |
| social_drive | REAL NN | — | 0.6，[0,1] |
| stress | REAL NN | — | 0.2，[0,1] |
| disappointment | REAL NN | — | 0.0，[0,1] |
| updated_at | TEXT NN | — | UTC now |

无外键。load_agent_state 无记录时构造模型并保存；不是 SQL 自动创建默认行。来源：[models/state.py](../models/state.py)。

### 3.3 relationships — 每主体当前关系快照

| 字段 | SQL 类型 / 约束 | SQL 默认 | RelationshipState 默认 / 校验 |
|---|---|---|---|
| subject_id | TEXT PK | — | 必填 str |
| trust | REAL NN | — | 0.5，[0,1] |
| familiarity | REAL NN | — | 0.1，[0,1] |
| reciprocity | REAL NN | — | 0.5，[0,1] |
| attachment | REAL NN | — | 0.1，[0,1] |
| interaction_count | INTEGER NN | — | 0，>=0 |
| last_interaction_at | TEXT，可空 | — | None |
| updated_at | TEXT NN | — | UTC now |

subject_id 不是指向用户/实体表的外键；当前没有用户或实体表。加载缺失主体时由 Python 创建默认行。来源：[models/relationship.py](../models/relationship.py)。

### 3.4 memories — 长期历史证据

| 字段 | SQL 类型 / 约束 | SQL 默认 | Memory 默认 / 校验 |
|---|---|---|---|
| memory_id | TEXT PK | — | mem_ + UUID |
| memory_type | TEXT NN | — | 必填枚举 |
| subject_id | TEXT，可空 | — | None，无 FK |
| content | TEXT NN | — | 必填 str；正式模型无长度限制 |
| epistemic_status | TEXT NN | — | observation，枚举 |
| confidence | REAL NN | — | 1.0，[0,1] |
| importance | REAL NN | — | 0.5，[0,1] |
| future_utility | REAL NN | — | 0.5，[0,1] |
| relationship_relevance | REAL NN | — | 0.0，[0,1] |
| statement_strength | INTEGER NN | — | 50，[0,100] |
| observed_at | TEXT，可空 | — | None；普通转换填 Event.timestamp |
| temporal_scope | TEXT NN | — | unknown，枚举 |
| valid_from | TEXT，可空 | — | None |
| valid_until | TEXT，可空 | — | None |
| modality | TEXT NN | — | asserted，枚举 |
| fact_status | TEXT NN | — | reported，枚举 |
| created_at | TEXT NN | — | UTC now |
| access_count | INTEGER NN | 0 | 0，>=0；保存函数显式传值 |
| last_accessed_at | TEXT，可空 | — | None |

没有内容去重、有效期顺序或时间一致性约束。来源：[models/memory.py](../models/memory.py)。

### 3.5 memory_sources — Memory 到 Event 的来源关联

| 字段 | SQL 类型 / 约束 | SQL 默认 | MemorySource 默认 / 校验 |
|---|---|---|---|
| memory_id | TEXT NN，复合 PK，FK | — | 必填 |
| event_id | TEXT NN，复合 PK，FK | — | 必填 |
| root_cause_id | TEXT NN | — | 必填；无 FK |
| source_role | TEXT NN | — | direct，枚举 |
| contribution_weight | REAL NN | — | 1.0，[0,1] |
| created_at | TEXT NN | — | UTC now |

PK=(memory_id,event_id)。FK：memory_id → memories.memory_id；event_id → events.event_id。未声明 ON DELETE/UPDATE 动作。相同 Memory/Event 不能用不同 role 或 root 再插入第二行。来源：[models/memory_source.py](../models/memory_source.py)。

### 3.6 claims — 可聚合语义属性槽

| 字段 | SQL 类型 / 约束 | SQL 默认（新建表） | Claim 默认 / 校验 |
|---|---|---|---|
| claim_id | TEXT PK | — | clm_ + UUID |
| subject_id | TEXT NN | — | 必填，无 FK |
| claim_type | TEXT NN | — | 必填枚举 |
| canonical_subject | TEXT NN | — | 必填 str |
| canonical_predicate | TEXT NN | — | 必填 str |
| canonical_object | TEXT，可空 | — | None |
| canonical_text | TEXT NN | — | 必填 str |
| temporal_mode | TEXT NN | — | unknown，枚举 |
| value_type | TEXT NN | — | unstructured，枚举 |
| status | TEXT NN | — | active，枚举 |
| created_at | TEXT NN | — | UTC now |

没有 canonical 字段组合唯一约束，语义去重由 Resolver 判断。subject_id 是稳定主体标识，canonical_subject 是槽描述字符串，两者没有数据库一致性校验。旧库迁移添加 value_type 时有 DEFAULT 'unstructured'，与新建表不同，见迁移章节。来源：[models/claim.py](../models/claim.py)。

### 3.7 claim_evidence — Memory 对 Claim 的证据

| 字段 | SQL 类型 / 约束 | SQL 默认 | ClaimEvidence 默认 / 校验 |
|---|---|---|---|
| claim_evidence_id | TEXT PK | — | cev_ + UUID |
| claim_id | TEXT NN，FK | — | 必填 |
| memory_id | TEXT NN，FK | — | 必填 |
| root_cause_id | TEXT NN | — | 必填，无 FK |
| stance | TEXT NN | — | 必填枚举 |
| statement_strength | INTEGER NN | — | 必填，[0,100] |
| memory_confidence | REAL NN | — | 必填，[0,1] |
| relation_confidence | REAL NN | — | 必填，[0,1] |
| evidence_value | INTEGER，可空 | — | None，[-100,100] |
| evidence_label | TEXT，可空 | — | None，最长 200 字符 |
| observed_at | TEXT，可空 | — | None |
| created_at | TEXT NN | — | UTC now |

FK：claim_id → claims.claim_id，memory_id → memories.memory_id；无显式删除/更新动作。UQ=(claim_id,memory_id,root_cause_id)。没有 Evidence→MemorySource 的复合外键；root 不必由 SQL 证明来自该 Memory。来源：[models/claim_evidence.py](../models/claim_evidence.py)。

### 3.8 claim_resolution_log — 每 Memory 最近处理标记

| 字段 | SQL 类型 / 约束 | SQL 默认 | 写入行为 |
|---|---|---|---|
| memory_id | TEXT PK，FK | — | → memories.memory_id |
| action | TEXT NN | — | 函数接受任意 str，实际流程 create/link/skip/deferred |
| reason | TEXT，可空 | — | 函数接受 str 或 None |
| resolved_at | TEXT NN | — | INSERT/UPDATE 显式使用 CURRENT_TIMESTAMP |

没有对应 Pydantic 行模型；resolved_at 虽由 SQL 生成，但不是 SQL DEFAULT。按 memory_id UPSERT，不保存完整历史，也不保存对应 claim_id 或完整 LLM 结果。

### 3.9 current_beliefs — 当前派生结果缓存

| 字段 | SQL 类型 / 约束 | SQL 默认 | CurrentBelief 默认 / 校验 |
|---|---|---|---|
| belief_id | TEXT PK | — | blf_ + UUID |
| claim_id | TEXT NN，UQ，FK | — | 必填；→ claims.claim_id，ON DELETE CASCADE |
| belief_type | TEXT NN | — | 必填枚举 |
| scalar_value | REAL，可空 | — | None；模型本身无 [-100,100] 限制 |
| categorical_value | TEXT，可空 | — | None；模型无标签长度限制 |
| boolean_value | INTEGER，可空 | — | bool 或 None，写入为 0/1/NULL |
| confidence | REAL NN | — | 必填，[0,1] |
| status | TEXT NN | — | 必填枚举 |
| evidence_count | INTEGER NN | — | 必填，>=0 |
| independent_root_count | INTEGER NN | — | 必填，>=0 |
| computed_at | TEXT NN | — | UTC now |
| resolver_version | TEXT NN | — | belief_v0.1 |

一个 Claim 最多一个当前结果，但不要求每个 Claim 都有结果。没有结果列与 belief_type 的互斥校验，没有与 Claim.value_type 的跨表一致性校验，也没有计数间关系校验。来源：[models/current_belief.py](../models/current_belief.py)。

### 3.10 Explicit Indexes

以下均为普通非唯一索引；PK/UQ 的唯一性另由表约束定义。

| 表 | 索引名 → 列 |
|---|---|
| events | idx_events_root_cause → root_cause_id；idx_events_timestamp → timestamp；idx_events_actor → actor_id；idx_events_type → event_type |
| memories | idx_memories_type → memory_type；idx_memories_subject → subject_id；idx_memories_created_at → created_at |
| memory_sources | idx_memory_sources_root → root_cause_id；idx_memory_sources_event → event_id |
| claims | idx_claims_subject → subject_id；idx_claims_predicate → canonical_predicate；idx_claims_status → status |
| claim_evidence | idx_claim_evidence_claim → claim_id；idx_claim_evidence_memory → memory_id；idx_claim_evidence_root → root_cause_id |
| current_beliefs | idx_current_beliefs_claim → claim_id；idx_current_beliefs_status → status |

## 4. Pydantic Enumerations & Non-persistent Models

这些枚举是 Python Literal 校验，SQL TEXT 没有相应 CHECK。

| 模型字段 | 允许值 |
|---|---|
| Memory.memory_type | episodic, semantic, relationship |
| Memory.epistemic_status | observation, user_claim, inference, hypothesis, self_generated |
| Memory.temporal_scope | point, current, ongoing, historical, future, timeless, unknown |
| Memory.modality | asserted, possible, conditional, counterfactual, desired, planned |
| Memory.fact_status | observed, reported, planned, expected, hypothetical |
| MemorySource.source_role | direct, supporting, derived |
| Claim.claim_type | preference, goal, fact, skill, relationship_pattern, behavior_pattern, identity, other |
| Claim.temporal_mode | current, historical, persistent, episodic, future, unknown |
| Claim.value_type / CurrentBelief.belief_type | scalar, categorical, boolean, unstructured |
| Claim.status | active, historical, dormant, unresolved |
| ClaimEvidence.stance | support, contradict, temporal_update, context |
| CurrentBelief.status | resolved, mixed, uncertain, insufficient |

models/memory.py 中 TemporalScope 定义两次，后一个含 future 的定义生效。Event 的 event_type/source/epistemic_status/scope 是普通 str，不受上述 Memory 枚举限制。

[MemoryCandidate / MemoryAnalysisResult](../models/memory_candidate.py) 不对应表：候选 content 长度 1～500，subject_kind=user/third_party/unknown（默认 user），epistemic_status 只允许 user_claim/inference，fact_status 不允许 observed；评分与强度范围同正式模型，但必填。时间/模态/事实状态三个字段做别名归一化。MemoryAnalysisResult 必填 memory_worthy，memories 默认空、最多五条；Analyzer 对 false 清空列表。subject_kind 不单独保存，因此 third_party 与 unknown 转成 subject_id=None 后不再由结构字段区分。

[ClaimResolutionResult](../models/claim_resolution.py) 也不对应表。action=create/link/skip；reason 长度 1～500。create 要求槽字段、类型和时态不为 None，link 要求 existing_claim_id；两者要求 stance/relation_confidence。数值、标签范围同 Evidence，但不强制 value_type 对应数值/标签非空，不能以 Prompt 要求替代校验。

模型默认与 SQL 默认独立；保存函数通常显式传入所有模型字段。模型没有启用 validate_assignment，后续直接赋值不等于自动重新校验；状态引擎自行截断范围。数据库函数的类型注解本身也不构成运行时重新校验。

## 5. Relationships & Provenance

```mermaid
erDiagram
    events ||--o{ memory_sources : event_id
    memories ||--o{ memory_sources : memory_id
    memories ||--o{ claim_evidence : memory_id
    claims ||--o{ claim_evidence : claim_id
    memories ||--o| claim_resolution_log : memory_id
    claims ||--o| current_beliefs : claim_id
```

这是外键关系；数据库不要求 Memory 至少有一个来源或 Claim 至少有一条 Evidence。State/Relationship 没有 Event 外键，保存的是当前快照。没有 users/entities/personality 表。

依据：[memory/engine.py](../memory/engine.py)、[claim/engine.py](../claim/engine.py)、[app/main.py](../app/main.py)。

1. 普通输入 Event 的 root 缺省为自身 event_id；没有自动跨消息根因合并或父子链构造。
2. Memory 没有 root 列。create_memory_from_candidate 把 user 主体映射为 Event.actor_id，其余映射 None；observed_at=Event.timestamp，非自然语言日期解析。
3. 同时构造一个 direct MemorySource，复制 Event ID/root，weight=1.0，由 Python 注入来源。
4. Claim Engine 读取全部来源，对 distinct root 各建一条 Evidence。复制 Memory 强度/置信度/observed_at，加入 Resolver 的 stance、关系置信度和值/标签。结构支持多来源，但当前自动创建只产生单来源。
5. Belief 在每个 Claim 内按 root 取最大有效权重贡献，防止同根 Memory 重复计入；Evidence UQ 并不禁止不同 Memory 使用同 root，两者职责不同。

root 与来源一致性是应用构造约定，没有 SQL 约束保证 events.root、memory_sources.root、claim_evidence.root 相等。link 的主体一致性由 Engine 检查，不是外键保证；save_memory 也没有显式验证 source.memory_id 必须等于所传 Memory.memory_id，正确配对依赖调用者及来源外键。

## 6. CurrentBelief Derivation & Reconstruction

**Design Decision：** Evidence 是依据，Belief 是派生缓存。完整算法见 [ARCHITECTURE.md](ARCHITECTURE.md)；当前实现为 [scalar_resolver.py](../belief/scalar_resolver.py)、[categorical_resolver.py](../belief/categorical_resolver.py)、[temporal.py](../belief/temporal.py)。

重建读取 Claim 的 claim_id/value_type/claim_type/temporal_mode，以及 Evidence 的 memory_id/root、数值或标签、statement_strength、memory_confidence、relation_confidence、observed_at。get_claim_evidence JOIN Memory 还返回内容、temporal_scope、modality、fact_status，但当前算法不使用这些附加字段。

权重为 strength/100 × 两项置信度 × temporal_weight；同 root 取最大，再满足条件时给最新贡献乘 1.15。preference 全部模式及 current goal 以 90 天半衰期衰减。Scalar 加权均值结合偏差一致性；Categorical 按标签累计权重。stance 不改变聚合，temporal_update 不替换旧证据。

evidence_count 不是表中全部行数：scalar 计有数值的行，categorical 计有效标签行，均在去重前；independent_root_count 是去重后贡献数，categorical 还过滤零权重，scalar 不过滤。全零权重 scalar 返回 value=0、confidence=0；无数值返回 None。Categorical 平局可返回 None，None 不等于 false 或中性标量。

重建需固定输入、算法版本、参考 now 和影响并列选择的顺序。函数可传 now，CLI 不传，时间变化会改变结果；新 ID/computed_at 也变化。查询只按 ce.created_at 排序，同时间没有次排序键。当前无完整输入/参数/贡献快照，也未持久化每次计算的贡献列表；仅存版本字符串不能独立恢复所有运行条件。

只实现 scalar/categorical；boolean/unstructured 是结构预留。Evidence 新增和时间流逝都不自动重算或标记过期。/resolve-beliefs 先读取最近最多 50 条 Claim 再筛类型，并非全量重建。清空 Claim 层再从 Memory 重跑涉及 LLM 决策，不等于从既有 Evidence 确定性重算，也不保证相同槽和 ID。

## 7. Serialization & Read Interfaces

依据：[database.py](../db/database.py)。

- Event.metadata → json.dumps(..., ensure_ascii=False) → metadata_json。get_recent_events 返回原始 dict，不自动 JSON 解码或构造 Event。metadata 值虽然标注 Any，非 JSON 可序列化对象仍可能在保存时报错。
- State、Relationship 和 get_memory 返回 Pydantic 模型，时间字符串由模型解析；get_claim 返回 dict，Claim Engine 在 link 时构造 Claim(**data)。
- 其余列表、来源、Evidence、Belief 查询主要返回 dict，不自动逐行模型校验。Belief boolean_value 因而读出仍是整数/NULL，而非统一转回 bool。
- get_claim_evidence 的 ce.* 包含创建证据时复制的分数，修改 Memory 后不会自动同步这些快照字段；Memory append-only 约定有助于避免分叉，但没有数据库禁止更新。
- get_all_current_beliefs JOIN Claim 返回 canonical_text、canonical_predicate、value_type，不按 subject 过滤。get_claims_for_subject 默认最近 50 条，不按 status 过滤。

## 8. Transactions, UPSERT & Deletion

依据：[database.py](../db/database.py)、[claim/engine.py](../claim/engine.py)。

| 操作 | 事务及冲突行为 |
|---|---|
| save_event | 单条 INSERT + commit；重复 ID 报错，不 UPSERT |
| save_agent_state | 按 state_id=1 UPSERT 所有状态字段 |
| save_relationship | 按 subject_id UPSERT 其余关系字段 |
| save_memory | Memory + 单条 Source 同事务，异常显式 rollback |
| save_claim_with_evidence | 新 Claim + Evidence 列表同事务，异常 rollback |
| save_claim_evidences | 整批 Evidence INSERT 同事务；重复唯一键不是忽略或合并 |
| mark_memory_claim_resolved | 按 memory_id UPSERT action/reason/resolved_at，单独提交 |
| save_current_belief | 按 claim_id UPSERT 所有结果字段，包含替换 belief_id |
| reset_claim_layer | 同事务依次删 current_beliefs、claim_evidence、claims、claim_resolution_log |
| clear_current_beliefs | 只删除 Belief 并提交，当前无 CLI 分支调用 |

整条用户输入链无全局事务。Claim/Evidence 与日志分开提交，前者成功而后者失败会留下可被再次处理的 Memory，可能撞 Evidence UQ 或重复创建槽；没有端到端幂等保证。底层保存函数允许空 Evidence 列表，没有“Claim 必须有证据”的数据库约束。

get_unresolved_memories 仅按“没有日志”筛选，无论日志 action 是 skip 或 deferred 都排除。日志每 Memory 一行，不是可追踪每次决策的审计流。即时无主体路径不写日志，补处理路径才写 deferred；没有自动实体补全与重试队列。

只有 CurrentBelief→Claim 显式 ON DELETE CASCADE；其他外键未声明级联，不能概括为删除 Event/Memory/Claim 会自动清理所有下游。reset 的显式顺序避免这些引用阻塞，保留 Event、Memory、Source、State、Relationship。实际外键删除/回滚边界待测试。

## 9. Initialization & Lightweight Migrations

initialize_database 读取 schema.sql，经 executescript 创建缺失表/索引，再调用 ensure_schema_migrations，以 PRAGMA table_info 检查列是否存在：

| 缺列 | 实际 ALTER |
|---|---|
| claim_evidence.evidence_value | ADD COLUMN evidence_value INTEGER，可空 |
| claim_evidence.evidence_label | ADD COLUMN evidence_label TEXT，可空 |
| claims.value_type | ADD COLUMN value_type TEXT NOT NULL DEFAULT 'unstructured' |

新建 claims 表的 value_type 没有 SQL DEFAULT，补列后的旧表有该 DEFAULT；应用保存函数显式传值，但直接 SQL 省略该字段的行为可能不同。补列不会按语义分类历史 Claim，也不会回填历史证据的值/标签。

CREATE TABLE IF NOT EXISTS 不负责校正已有表结构，当前检查不核验已有列类型、约束、索引定义或 FK；没有迁移版本表、回退框架或全 Schema 对齐验证。脚本执行与后续补列未由源码建立统一的显式 BEGIN 迁移事务，不能宣称初始化全程原子。实际旧库兼容和失败恢复待验证；本次没有运行任何迁移。

## 10. Reserved Fields & Consistency Risks

| 项目 | 当前事实 / 风险 |
|---|---|
| Memory 有效期、访问字段 | 可存储，普通流程不填有效期、不更新访问统计，无检索/过期执行 |
| 来源 supporting/derived、weight | 类型可表达，自动路径固定 direct/1.0；weight 未进 Belief |
| importance/utility/relevance | 存储与展示，不是聚合真实性权重或额外入库阈值 |
| stance、模态、事实状态 | 部分进入 LLM payload，现有 Belief 不据此排除或反转证据 |
| Claim.status | 创建 active，没有状态生命周期；查询不筛 active |
| Event 因果字段 | 可存储，无多源事件链生产与因果有效性检查 |
| 模型与 SQL | 枚举、范围、长度多数不下沉；直接 SQL 可绕过，dict 查询不会统一重验 |
| 值类型关联 | 无跨表 value_type/belief_type 校验，无 scalar/label/boolean 互斥或必填约束 |
| 主体与 root | 无实体 FK、root FK、Evidence 来源复合 FK；语义一致依赖 Engine |
| 快照与新鲜度 | State/Relationship/Belief 无历史表，无 Event 应用标记或 Belief 过期标记 |
| 时间与排序 | 格式/时区混用及同时间无次排序键可能影响顺序、平局和复现；实际边界待验证 |

当前没有用户/实体、Embedding、Persona、反思、完整证据过滤或版本历史的数据表；相关能力仍为 Planned。字段预留不代表运行流程已完成。以上风险记录不构成本次结构变更建议。

## 11. Architecture Cross-check & Validation Status

未发现当前核心表结构、Provenance、派生 Belief 和事务描述与 ARCHITECTURE.md 有实质矛盾；本文补充 SQL 与模型约束差异、新旧库默认值差异和接口边界。

核心文档清单与职责见 [ARCHITECTURE §13](ARCHITECTURE.md)，协作规范见根目录 [AGENTS.md](../AGENTS.md)。

**Verified：无新增运行验证。** 后续建议验证的范围为：新旧库补列与失败恢复；FK、唯一键、NULL 主键及删除动作；批量写回滚与日志失败重处理；JSON/日期/布尔往返；直接 SQL 非法值与模型加载；零权重/缺值/并列 root/混合时区；固定 now 的 Belief 重建及超过 50 条的查询边界。已有三个 Belief/Temporal 测试文件仅是源码证据，本次未执行，不能推定通过。
