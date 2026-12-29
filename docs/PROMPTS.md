# Personality Agent — Prompt Design & Invocation

> 整理日期：2026-11-11（Asia/Shanghai）。依据当前工作区源码静态核对，未运行测试、调用外部 LLM、调整参数或修改实际 Prompt。  
> Implemented=源码存在；Verified=有实际执行结果，本次无新增 Verified；Design Decision=既有设计原则；Proposed=待审核方案，不表示已实施或获批。

## 1. Responsibilities & Sources

当前有 **两类主要业务 Prompt**，不是聊天回复 Prompt，也不是 Belief/Persona Prompt：

| Prompt | 实际定义 | 调用入口 | 返回模型 |
|---|---|---|---|
| Memory Analyzer | [memory/analyzer.py：SYSTEM_PROMPT](../memory/analyzer.py) | analyze_event_memory(event, client) | MemoryAnalysisResult |
| Claim Resolver | [claim/resolver.py：SYSTEM_PROMPT](../claim/resolver.py) | resolve_memory_claim(memory, existing_claims, client) | ClaimResolutionResult |

两者均为模块级多行字符串常量，示例直接嵌入其中；没有独立 Prompt 文件、模板注册器或 Prompt 版本标识。本文记录主要逻辑与接口，不复制完整常量，真实文本以源码为准。

**Design Decision：** 持久状态不只存在于模型上下文；LLM 提供语义提取与槽判断，Python 注入正式 ID/来源并计算最终 scalar/categorical Belief。结构化结果仍可能错误，不等于客观事实或已校准置信度。依据：[ARCHITECTURE §8、§9](ARCHITECTURE.md)、[DATA §5、§6](DATA.md)、[PA-ADR-001、003、004](DECISIONS.md)。

当前 LLM 不负责直接生成 Event root、最终 Belief、State/Relationship 数值更新或人格更新。普通 CLI 没有记忆召回与回复生成闭环；Accepted MVP Goals 中正确召回、关系影响实际行为和防自激目标不能由这两类 Prompt 的存在证明完成。依据：[ROADMAP §3～5](ROADMAP.md)。

## 2. Shared Message Organization & Call Flow

两类函数都新建恰好两条消息，不追加历史 assistant 消息或会话记录：

```text
messages[0] = {role: system, content: 对应 SYSTEM_PROMPT}
messages[1] = {role: user, content: 固定任务前缀 + 两个换行 + JSON payload}
→ client.generate_json(messages)
→ 原始字符串
→ json.loads
→ 对应 Pydantic model_validate
→ Python Engine 构造正式对象 / 持久化
```

Analyzer 前缀为分析当前事件并只返回 JSON 的指令；Resolver 前缀为针对已有 Claims 解析 Memory 的指令。payload 使用 json.dumps(ensure_ascii=False, indent=2)，中文不被 ASCII 转义。原始 content 作为 JSON 字段传递；JSON 序列化不是语义真实性验证，也不保证内容中的指令不会干扰模型。

[app/main.py](../app/main.py) 启动时创建同一客户端并注入两类函数。每条普通消息先做一次 Analyzer；对每条成功保存且有主体的 Memory 再做一次 Claim Resolver。五条候选上限使正常路径最多六次串行请求。/resolve-claims 可只运行 Claim 路径；/resolve-beliefs 是本地算法，不调用 LLM。配置错误会在进入 CLI 循环前退出。

## 3. Memory Analyzer — Actual Prompt & Input

### 3.1 Input payload

依据：[analyze_event_memory](../memory/analyzer.py)。

| 字段 | 来源 |
|---|---|
| event_type | Event.event_type |
| source | Event.source |
| actor_id | Event.actor_id，可为 None |
| content | Event.content，可为 None |
| timestamp | Event.timestamp.isoformat() |
| epistemic_status | Event.epistemic_status |

未传 event_id、root_cause_id、causal_parent_id、Event.confidence、scope 或 metadata，也未传历史 Event/Memory、State、Relationship、Claim、CurrentBelief。Prompt 描述分析一个 user event，但函数本身没有 event_type=user_message 的前置校验；当前 CLI 调用路径提供用户消息。

### 3.2 Prompt requirements（模型指令，不全是系统保证）

- 判断是否有值得保留的长期信息，普通闲聊通常不记；允许重复独立陈述成为后续证据。
- episodic 表示具体经历，semantic 表示有用事实/偏好/目标/技能/计划，relationship 表示用户与 Agent 的具体互动事实。
- 不编造，最小推断；一次事件不直接概括为稳定能力或行为模式。
- 区分第三方观点与用户观点、计划与完成事件、条件句与断言；允许偏好变化。
- 忠实转述用 user_claim，有限推断用 inference；subject_kind 区分 user、third_party、unknown。
- 内容简洁中文、只返回 JSON，最多五条；按指定枚举输出。
- confidence 是提取是否反映来源的把握；importance 是重要性；future_utility 是未来用途；relationship_relevance 是关系相关性；statement_strength 是用户表达命题的明确坚定程度，不是客观真值或偏好方向。

代码不判定中文、是否幻觉、推断是否最小、信息是否值得记忆或主体是否判断正确。这些要求仍需语义场景评估。

## 4. Memory Analyzer — Output & Validation

依据：[models/memory_candidate.py](../models/memory_candidate.py)。

| 输出字段 | 实际代码约束 |
|---|---|
| memory_worthy | 必填 bool，Pydantic 默认转换规则，非 strict 模式 |
| memories | MemoryCandidate 列表，默认 []，最多五条 |
| memory_type | episodic / semantic / relationship，必填 |
| subject_kind | user / third_party / unknown，默认 user |
| content | str，长度 1～500；不检查仅空白或中文 |
| epistemic_status | user_claim / inference，必填 |
| confidence、importance、future_utility、relationship_relevance | 必填 float，[0,1] |
| statement_strength | 必填 int，[0,100] |
| temporal_scope | point / current / ongoing / historical / future / timeless / unknown，必填 |
| modality | asserted / possible / conditional / counterfactual / desired / planned，必填 |
| fact_status | reported / planned / expected / hypothetical，必填 |

三个 before validator 对 temporal_scope/modality/fact_status 做 strip、lower、空格/连字符转下划线及别名映射。例如 present→current、past→historical、upcoming→future；hedged→possible、wish→desired；prediction→expected、uncertain→hypothetical。完整映射以模型文件为准。Prompt 禁止同义枚举输出，而代码容错接受其中部分同义值；两者不是同一强度的限制。其他枚举没有同样的归一化器。

先校验完整结果，再在 memory_worthy=false 时清空 memories。因此 false 携带非法候选也可能先校验失败，不是完全忽略候选。true+空列表允许通过；没有 importance 等分数的额外入库阈值。缺少 subject_kind 会默认 user，这是潜在主体误归风险，不能声称主体必须由模型显式确认。

MemoryCandidate 比正式 Memory 更窄：正式模型还有 observation/hypothesis/self_generated 等 epistemic_status，fact_status 还有 observed；这些不是当前 Analyzer 的可用输出。候选不包含日期有效区间、正式 Memory ID 或来源 ID。

## 5. Claim Resolver — Input & Candidate Claims

依据：[resolve_memory_claim](../claim/resolver.py)、[claim/engine.py](../claim/engine.py)、[db/database.py](../db/database.py)。

User payload 有 new_memory 与 existing_claims 两个顶层键：

| 区域 | 实际包含字段 |
|---|---|
| new_memory | memory_id、memory_type、subject_id、content、confidence、statement_strength、observed_at（ISO 或 null）、temporal_scope、modality、fact_status |
| 每条 existing_claims | claim_id、claim_type、canonical_subject、canonical_predicate、canonical_object、canonical_text、temporal_mode |

Engine 先要求 Memory.subject_id 非 None，查询同主体最近创建的最多 50 条 Claim；不按 active 筛选，不做语义检索或分批遍历。Resolver 函数本身接受传入的列表，不自行查库或限制数量。候选未传 value_type、subject_id、status、Evidence、CurrentBelief；Memory payload 也未传 epistemic_status、root、来源或 importance 等评分。

因此 Prompt 虽要求判断矛盾/时间更新，模型没有完整历史证据与当前值；link 到已有 categorical 槽时也没有明确的候选 value_type 字段。候选之外的旧槽可能被遗漏，产生重复槽的风险未由数据库语义唯一约束消除。

## 6. Claim Resolver — Instructions & Output

### 6.1 Decisions and semantic requirements

- create：新建语义属性槽；canonical_text 描述槽而非复述 Memory 的当前值。用户 canonical_subject 使用 user，predicate 要求简洁 snake_case，object 在适用时提供。
- link：不同措辞表达同一属性时关联已有槽，不合并不同主体或无关属性。
- skip：保留 Memory，但一次性经历等不必强行聚合为 Claim。
- 保留 Memory 历史，不删除/改写旧记忆；计划不当作已完成事实；单次事件不自动视为稳定模式，偏好和目标可随时间变化。
- stance：support（相容支持）、contradict（近似同时的冲突）、temporal_update（属性随时间变化）、context（有关但不直接决定值）。这些是输出语义要求，不是现有 Belief 的不同计算分支。
- value_type：scalar 表示方向/程度，categorical 表示类别，boolean 表示自然二元命题，unstructured 用于其余情况，不强制标量化。
- evidence_value：可解释标量的 [-100,100] 整数，偏好示例中 0 表示中性、正负表示喜恶；它不等于 statement_strength。强烈确信“一般般”可以高强度但接近零值。
- categorical 要求 evidence_label，代表本条证据的类别，而非槽固定值；要求简洁 snake_case。scalar 的 label 通常为 null，categorical 的 value 通常为 null。

### 6.2 Pydantic output contract

依据：[models/claim_resolution.py](../models/claim_resolution.py)。

| 字段 | 实际约束 / 默认 |
|---|---|
| action | 必填 create / link / skip |
| existing_claim_id | str 或 None，默认 None；link 要求非空字符串（不做 strip） |
| claim_type | 默认 None；create 要求非 None；preference/goal/fact/skill/relationship_pattern/behavior_pattern/identity/other |
| canonical_subject/predicate/text | str 或 None，默认 None；create 要求非 None，但不检查空串、snake_case 或槽语义 |
| canonical_object | str 或 None，默认 None；create 也允许 None |
| temporal_mode | 默认 None；create 必须提供 current/historical/persistent/episodic/future/unknown |
| value_type | 默认 None；create 必须提供 scalar/categorical/boolean/unstructured |
| stance | 默认 None；create/link 必须提供四种 stance 之一 |
| relation_confidence | 默认 None，提供时 [0,1]；create/link 必填 |
| evidence_value | 默认 None，提供时 int [-100,100] |
| evidence_label | 默认 None，提供时 str 最长 200，不检查非空或 snake_case |
| reason | 所有 action 都必填 str，长度 1～500；无“仅非空白”校验 |

skip 跳过后置条件检查，但输入字段类型/枚举/范围仍经过基础字段校验。link 不要求 create 字段为 null，create 不强制 existing_claim_id 为 null；也不按 value_type 强制 value/label 必填、互斥或匹配。两个结果模型均未声明 strict 或 extra='forbid'；未配置额外字段拒绝，不能称为严格业务 JSON Schema 执行。

## 7. Validation & Error Boundaries

当前 Provider 只发送 response_format={type: json_object}，**没有**把 Pydantic 生成的 JSON Schema、strict structured output schema 或工具函数参数 Schema 发送到服务端。代码中也没有业务 model_json_schema() 调用。Prompt 内示例不等于 JSON Schema。

| 层 | 实际处理 | 未覆盖边界 |
|---|---|---|
| HTTP Provider | POST、raise_for_status、响应 JSON 读取、取 choices[0].message.content，拒绝 None/空白 | 不检查 finish_reason、截断、usage 或响应字段完整性；异常可上传 |
| 业务 JSON 解析 | json.loads；JSONDecodeError 包装成各自 RuntimeError | 不剥 Markdown 代码围栏，不修复 JSON、不重试 |
| Pydantic | 模型字段、枚举、范围及后置条件 | 不验证事实、主体、语义槽质量或 Prompt 全部规则 |
| Claim Engine | create/link 查来源；link 检查 Claim 存在、subject 一致 | 未强制 link ID 属于传入候选列表；只检查持久 Claim 存在且同主体 |
| CLI | process_memory 捕获 Analyzer 异常后返回；单 Memory 保存失败继续；process_claim 捕获 Claim 异常 | 没有完整恢复、自动重试或全局事务 |

JSON 字段校验发生在本地，不是调用模型前的服务器强制校验。Memory 保存发生在 Claim 解析之前；Claim 失败仍可留下 Memory。Event、State、Relationship 更早已提交。Claim/Evidence 与 resolution log 又分开提交，不能将成功响应解释为整个处理链原子完成。细节见 [DATA §8、§9](DATA.md)。

## 8. Field Mapping & Provenance Ownership

依据：[memory/engine.py](../memory/engine.py)、[claim/engine.py](../claim/engine.py)。

| Prompt 输出 | 正式对象 / 写入方式 |
|---|---|
| MemoryCandidate 的类型、内容、epistemic_status、评分、强度、temporal_scope、modality、fact_status | 同名映射到 Memory |
| subject_kind=user | Memory.subject_id=Event.actor_id |
| subject_kind=third_party/unknown | Memory.subject_id=None；当前正式行不单独保存 subject_kind |
| memory_worthy | 控制是否处理候选，不写成 Memory 字段 |
| create 的槽字段、claim_type、temporal_mode、value_type | 映射新 Claim；subject_id 来自 Memory，status 固定 active，ID/created_at 由 Python 生成 |
| link 的 existing_claim_id | 读取已有 Claim，不用返回的 create 字段覆盖槽 |
| stance、relation_confidence、evidence_value、evidence_label | 映射 ClaimEvidence；每个 distinct 来源 root 一条 |
| action、reason | 写入 claim_resolution_log；不是完整 Prompt/响应审计记录 |

Memory ID、Event ID/root 关联不由 LLM 选择。Memory.observed_at=Event.timestamp，不来自候选自然语言日期；创建一个 direct MemorySource，contribution_weight=1.0。Evidence 的 root 从已存来源读取，statement_strength、memory_confidence、observed_at 从 Memory 复制；Prompt 不输出最终 Belief。

无主体 Memory 在即时 CLI 不调用 Claim Resolver；补处理时写 deferred。deferred 不是 Prompt action，也不是自动重试机制。未来三类实体方向已在 [PA-ADR-007](DECISIONS.md) 接受，但 Resolved Third Party / Unresolved Third Party / Generic Unknown 尚未成为这两类 Prompt 的正式输出结构。

Claim Prompt 可以输出 boolean/unstructured 类型，不表示已有对应 Belief Resolver，也没有专用 boolean Evidence 输出字段。当前只有 scalar/categorical 本地聚合；stance、模态和事实状态没有改变其聚合逻辑。null、中性标量 0 和 false 不能混同。

## 9. Provider Abstraction & Current DeepSeek Settings

依据：[llm/base.py](../llm/base.py)、[llm/factory.py](../llm/factory.py)、[llm/deepseek.py](../llm/deepseek.py)。

LLMClient 是 Protocol，唯一方法 generate_json(messages: list[dict]) -> str，没有 Schema 参数、异步/流式接口或解析后业务类型。上层依赖该接口，Provider 负责具体 API 格式。当前工厂只实现 deepseek，其他字符串抛 ValueError；这不代表其他 Provider 已兼容。

| 项目 | 当前代码配置 |
|---|---|
| 环境加载 | factory 和 deepseek 模块调用 load_dotenv() |
| LLM_PROVIDER | 默认 deepseek，转 lower 后选择；不 strip |
| DEEPSEEK_API_KEY | 构造时读取，缺失/空值抛 RuntimeError；不在构造时验证远端 |
| DEEPSEEK_BASE_URL | 默认 https://api.deepseek.com，去尾部斜线 |
| LLM_MODEL | 默认 deepseek-flash；这是源码默认，不是本次模型可用性或质量评估 |
| 请求 | base_url + /chat/completions；Bearer 认证，JSON body |
| response_format | json_object |
| temperature | 0.1，写在适配器内 |
| max_tokens | 2000，写在适配器内 |
| httpx | 每次同步 Client(timeout=60.0)，POST 后读取响应 |

实际环境变量可能覆盖默认；本次未读取密钥、确认账户配置或调用服务。没有重试、自动修复、故障转移或温度/最大 token 的独立环境变量入口。低温度不保证相同响应，也不证明语义正确。

**Design Decision / 抽象方向：** 保持模型外的状态与 Provider 边界，DeepSeek 不是不可替换的长期依赖；其他模型适配不能由接口存在推断已完成。具体迁移选择和评估标准未确定，参考 [PA-ADR-001、004](DECISIONS.md)。

## 10. Prompt Versioning & Model Replacement

### 10.1 Current facts

两个 SYSTEM_PROMPT 无独立版本号、哈希或变更日志；调用记录没有保存 Prompt、Provider、模型、参数、输入输出或校验版本的完整快照。Claim reason 日志不是这些信息的替代品。belief_v0.1 是 Resolver 版本，不是 Prompt 版本；Release v0.1.5、M01–M08 也不构成 Prompt 版本编号。本文不为现有 Prompt 追认虚构编号。

**Design Decision：** 保留来源、区分语义判断与确定性聚合、原始 Memory 不因后续权重变化改写；未来自生成内容不能无条件强化人格。模型替换不应被解释为把状态重新移回模型，或默认旧证据应全部重写。实现与验收范围需用户批准。

### 10.2 Proposed — Not implemented or approved

以下仅为待讨论的版本化方案，不是新任务或已批准数据结构：

- 是否对每类 Prompt 单独记录不可变文本标识，并关联输出模型、字段语义与消息构造版本；具体编号/哈希方案待定，本次不分配编号。
- 是否在受控评估记录中关联 Provider、model、参数、输入、原始响应和校验结果；保存位置、敏感内容范围和保留策略待审核，不擅自提出数据库迁移实施。
- Prompt 或模型替换前，对同一已批准场景比较结构合规、主体/计划判别、槽复用、值/标签一致性及错误边界；测试样本、阈值和验收标准待审核。
- Prompt 输出契约变化是否需要兼容策略、历史回放或旧记录重处理，由用户决定；不默认批量重跑 LLM 或覆盖旧 Memory。

Provider 抽象只是替换入口，不保证不同模型对 system/user 角色、JSON object 模式和 token 参数具有相同行为；具体适配须另行验证。这些 Proposed 项不改变 [ROADMAP](ROADMAP.md) 的 Release 权限、Milestone 规划或四项 Accepted MVP Goals，也不自动扩展 MVP 范围。

## 11. Known Gaps & Validation Backlog

| 差距 / 风险 | 当前实际边界 | 尚需验证 |
|---|---|---|
| Prompt 示例不全合法 | Claim 的部分 link/skip 示例缺逗号，含重复示例和分隔标记；未修改 | 对 JSON 合规和选择行为的影响 |
| 强语义指令不等于代码保证 | 不幻觉、最小推断、中文、snake_case、正确主体/槽主要由模型遵循 | 闲聊、混合主体、引用观点、否定、计划、条件和一次性经历 |
| 结构容错与指令不同 | 三个候选枚举有别名映射，subject_kind 默认 user，模型未启用 strict/extra 禁止 | 缺字段、额外字段、可转换值、空白、非法枚举/越界 |
| value/label 交叉检查缺失 | Categorical 可无 label，scalar 可无 value，未要求互斥 | create/link 的缺值、错类型及下游 insufficient 行为 |
| 历史上下文有限 | Analyzer 单 Event；Resolver 候选最多 50 且无 Evidence/Belief/value_type | 旧槽漏选、近义槽重复、冲突与时间更新误判 |
| 推断身份未传完整 | Claim payload 无 Memory.epistemic_status | inference 在聚合时是否被误作直接陈述；预期处理仍待确认 |
| 计划等标签无聚合门禁 | fact_status/modality 参与语义判断但不改变 Belief 权重 | 假设/计划被误作当前属性证据的边界 |
| 来源控制仍不完整 | Python 注入 root，但每条用户输入新根；无完整反思/人格 Evidence Filter | 同源传播及自生成内容重复强化不能由 Prompt 单独证明防住 |
| 错误与长度 | max_tokens=2000，无 finish_reason 检查、重试、修复或输入 token 预算 | 截断、超时、非预期响应、无效 JSON、校验失败后的数据状态 |
| 指令混入业务文本 | JSON 序列化不提供语义隔离保证 | 输入或 Memory 中伪装任务指令的遵循边界；本次未进行攻击/质量评估 |
| 版本及审计不足 | 无独立 Prompt 标识或完整运行快照 | 未来变更影响如何复现和比较，方案仍 Proposed |

现有 tests/ 中是 Belief/Temporal 算法测试，不是这两类 Prompt 的语义、HTTP 或全链路质量评估。没有本次测试结果、Provider 可用性结论或模型质量评分；上述条目是待验证事项，不声称每项都已造成故障。

## 12. Documentation Boundary

本文与 [ARCHITECTURE](ARCHITECTURE.md)、[DATA](DATA.md)、[DECISIONS](DECISIONS.md)、[ROADMAP](ROADMAP.md) 交叉引用：当前实际 Prompt 以两个 Python 字符串常量为准，已确认原则以 ADR 与用户确认范围为准，版本化仅列 Proposed。核心文档清单见 [ARCHITECTURE §13](ARCHITECTURE.md)，协作规范见 [AGENTS.md](../AGENTS.md)；文档整理不改变实际 Prompt、模型参数或数据库。
