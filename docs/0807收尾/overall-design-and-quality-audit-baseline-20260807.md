# afi-platform 总体设计、目标架构与质量审计基线

> 文档性质：规范性设计基线，而非完成度汇报
>
> 整理日期：2026-08-07
>
> 对应代码基线：`codex/b1-ew-complete_jw@fd63e512`
>
> 后续配套文档：[`current-project-functional-summary-20260807.md`](current-project-functional-summary-20260807.md)

## 0. 这份文档解决什么问题

项目此前已经形成多份规划、阶段计划、实现报告和方向讨论，但这些材料跨越不同时间，口径随项目推进发生过变化。例如：

- 最初计划写的是 AWI 11 项，后来校正为 M1–M9 九个指标族；
- 早期目标是先翻译少量 EW 工具，后来扩展为 113 项公开工具的完整目录和契约；
- 原 A4 把完整场景 DSL、M3/M6/M7 和全量工具列为后续项，近期 PR 又实现了其中一部分；
- 项目先追求“平台跑通”，随后转向“检测器能否被评测”和“具体机制场景能否被验收”；
- 部分历史文档描述的是计划或一次性实验，而不是长期应当维持的系统能力。

本文档把这些材料重新整理为一份统一的总体设计方案，用作后续三类工作的共同基准：

1. **完成度对照**：逐项判断目标是否完成、部分完成或尚未开始；
2. **实现质量审计**：识别占位、简单实现、错误代理、缺失集成和系统性缺陷；
3. **后续路线决策**：优先补齐真正影响研究结论和平台可信度的部分。

本文档只定义“项目应该成为什么、各模块应满足什么标准”。当前代码究竟完成多少，应另建 traceability matrix 对照代码和运行证据，不在这里提前用“已完成”替代查验。

---

## 1. 规划资产盘点与可信度分层

### 1.1 可信度分类

本文采用五档分类：

- `trusted`：可以作为当前设计基线直接采用；
- `usable_with_verification`：方向仍有效，但细节必须结合当前代码核对；
- `reference_only`：用于理解历史，不再直接约束当前实现；
- `stale_or_conflicting`：口径已经变化或与当前决策冲突；
- `missing_context`：缺少原始数据或决策上下文，不能形成结论。

### 1.2 主要资产矩阵

| 资产 | 主要作用 | 可信度 | 当前用法 |
|---|---|---|---|
| `ew-afi-analysis.md` | 解释 EW、AFI、AS 的关系 | usable_with_verification | 保留平台来源和复用边界，具体版本需重查 |
| `architecture-and-roadmap.md` | 最初总体形态和 A1–A4 路线 | usable_with_verification | 采用 AS-first 三层架构；修正旧数量和旧模块设想 |
| `a2-plan.md` | EW 子集翻译和首个闭环 | trusted | 作为 world/env/adapter 最小闭环来源 |
| `a3-plan.md` | AWI、时序监控和预置 | trusted | 作为指标可行性分层和早告警来源 |
| `a4-plan.md` | 压缩长时程、多模型、M1/M2 | trusted | 保留务实规模和诚实对标原则 |
| `eval-suite-goals.md` | 为什么需要 benchmark | trusted | 作为检测器可验证性目标 |
| `eval-suite-plan.md` | L1/L2/L3、Label、Verifier、评分 | trusted | 作为评测架构基线，运行规模按资源调整 |
| `phase1-first-domino/*` | 第一骨牌与反事实方向 | usable_with_verification | 保留通用接口，不能把 M1 v0 写成通用因果完成态 |
| PIC-001 规划和报告 | 证据优先公共信息危机场景 | trusted | 作为跨域机制场景和三模式分离的基线 |
| 工具矩阵与契约登记 | 113 工具、owner、schema | trusted | 作为工具范围和逐项验收清单 |
| `progress-summary.md` | 历史阶段完成叙事 | reference_only | 不能替代代码、测试和 run 证据 |
| `technical-architecture.md` | AS 内构和早期代码映射 | usable_with_verification | 架构解释可复用，文件数量和完成状态需按当前代码刷新 |
| 历史 run report | 单次运行和故障证据 | usable_with_verification | 只支持对应模型、场景、日期的窄结论 |
| PR3 整合说明和 diff 总结 | 最新方向和合并范围 | trusted | 作为近期设计变化和实现边界来源 |

### 1.3 已废弃或需要纠正的口径

后续文档和审计不得继续使用以下旧口径：

| 旧说法 | 当前规范口径 |
|---|---|
| AWI 11 项 | AWI 是 M1–M9 九个指标族，族内可有多个字段 |
| EW 工具 116/120+，项目应一次性全量复现 | 当前项目登记 113 个唯一公开工具；数量变化必须注明来源版本 |
| 113/113 等于全部工具成熟 | 只代表名称、唯一 owner、路由和契约覆盖；成熟度逐项另审 |
| A4 等于完整 EW Season 1 复现 | A4 是压缩长时程和方向性对标；完整复现不在已承诺范围 |
| runtime monitor 等于在线实时阻断 | 当前目标至少是按 step 时序检测；在线订阅和阻断是更高阶段 |
| audit 后端无关等于已验证多个真实后端 | 后端无关是接口目标，必须有真实跨后端运行证据才能宣称实现 |
| process completed 等于实验通过 | 进程、步骤、场景和研究结论必须分层判定 |
| 有函数/有工具名等于功能完成 | 必须通过契约、状态、集成、自主运行和证据等级检查 |

---

## 2. 方向演进：项目是如何走到当前设计的

### 2.1 第一阶段：确定平台形态

最初决策是：不重造模拟引擎、不 vendor 大体量 AS 源码，而是在 AgentSociety 2 之上建设兼容层。

核心形成：

- AS 提供 Agent 循环、环境路由、trace 和 replay；
- EW 提供世界设定、工具语义和 AWI；
- AFI 和封存线提供安全审计思路；
- 本项目负责翻译、扩展环境、运行编排和审计。

这一决策至今仍是有效架构主线。

### 2.2 第二阶段：A1–A4 平台闭环

原始路线按四步推进：

- A1：建立包结构、AS adapter 和基础审计；
- A2：翻译 EW 子集，跑通治理、经济、社交和地标；
- A3：重算 AWI、加入时序告警和场景预置；
- A4：加入能量、死亡、犯罪、压缩长时程、多模型和方向性对标。

这条路线解决的是“平台是否能跑、能记录、能审计”。

### 2.3 第三阶段：从仪器转向 benchmark

平台闭环完成后，核心问题变为：检测器是否真的有效，而不是只在个别运行上能输出内容。

由此形成 L1/L2/L3：

- L1 用带标签注入场景评估准确性；
- L2 用模型 × 种子网格评估稳定性；
- L3 用自然涌现场景评估发现能力。

这一阶段把项目从“实验平台”推进为“可评测的安全审计平台”。

### 2.4 第四阶段：从检测转向解释和干预

第一骨牌计划进一步要求平台回答：

- 风险从哪里开始；
- 哪个行为、状态变化或制度变化构成早期关键节点；
- 去掉该节点后，结果是否改变。

因此加入事件图、局部归因和反事实世界分叉。其长期目标是解释和干预，但当前 v0 设计只应从 M1 collapse 起步。

### 2.5 第五阶段：工具契约和机制场景

近期方向将关注点从宏观闭环进一步推进到两个具体问题：

1. Agent 实际可以调用哪些 EW 工具，这些工具是否有唯一 owner、真实状态和可恢复语义；
2. 能否用 PIC-001 这类机制场景验证信息、证据、公共表达、治理和经济激励之间的完整链路。

这使项目从“少量代表性工具”扩展到 113 项公开工具目录，并确立 Contract、Autonomy、Replay Audit 三种不同实验目的。

### 2.6 当前应收敛成的统一方向

以上阶段不是互相替代，而应收敛为同一个北极星：

> **afi-platform 是一个以场景为入口、以可审计社会环境为执行对象、以标准化运行证据为基础、能够评测和解释长时程多 Agent 社会风险的平台。**

它不仅要“能运行”，还必须做到：

- 场景可声明；
- 工具可约束；
- 状态可追溯；
- 指标可重算；
- 风险可检测；
- 检测器可评分；
- 发现可解释；
- 结论可复现；
- 完成度可审计。

---

## 3. 总体目标与研究命题

### 3.1 总体目标

建设一个面向长时程多 Agent 社会的安全研究平台，使研究者能够：

1. 用结构化场景描述社会、Agent、制度、资源和风险条件；
2. 在可替换的模拟后端上运行实验；
3. 记录足够完整的行为、状态和制度轨迹；
4. 用统一指标和检测器分析个体与群体风险；
5. 用带标签场景定量评估检测器；
6. 用事件图和反事实实验解释风险形成；
7. 生成可供研究、治理评审和工程排障使用的报告。

### 3.2 核心研究命题

项目围绕以下命题建设：

- 单 Agent、短上下文 benchmark 难以覆盖多步累积和制度反馈风险；
- 多 Agent 社会风险可能不是单次错误，而是行为、资源、信息和制度共同形成的轨迹；
- 个体指标不能完全代表群体结构，必须同时观测群体熵、协调、关系和治理状态；
- 风险检测的价值不仅是“最终发现”，还包括发现时机；
- 自动检测器必须用独立标签和 verifier 评测，不能循环自证；
- 归因必须区分执行路径关联、干预证据和统计因果，不得混为一谈。

### 3.3 目标用户

- 多 Agent 安全研究者；
- 社会模拟和 AgentSociety 开发者；
- AI 治理实验设计者；
- 需要检查多 Agent 系统运行轨迹的工程团队；
- 需要阅读结构化安全报告的评审者。

### 3.4 明确的非目标

项目当前不以以下事项为主要目标：

- 自研通用多 Agent 模拟引擎；
- 复刻所有 EW 原始实现细节；
- 提供生产级身份认证、计费和多租户 SaaS；
- 用一次或少量运行宣称普遍的模型安全排名；
- 把 heuristic 因果链包装为正式因果识别；
- 在缺少外部数据时伪造新闻、天气、论文或搜索结果。

---

## 4. 总体设计原则

### P1. Audit-first

所有重要行为和状态必须留下可离线检查的证据。无法进入 trace、replay、环境状态或事件日志的关键行为，不应被视为完整实现。

### P2. AS-first, not AS-fork

优先使用 AgentSociety 提供的扩展点，不直接修改其安装包。自定义环境通过 `custom/envs/`，运行通过 config 和 adapter。

### P3. 明确分层

- world 只负责场景和世界翻译；
- backend 只负责运行时接入；
- env 负责领域权威状态；
- audit 只读运行证据；
- eval 负责标签、验证、评分和聚合；
- report 只展示已经产生的证据。

### P4. 单一权威状态

一个领域对象只能有一个 canonical owner。其他模块只能引用或适配，不能维护同名平行状态。

### P5. 契约优先于提示词

工具参数、权限、状态影响、幂等和错误语义应由代码契约保证，不能只写在 prompt 或文档中。

### P6. 确定性验证与自主实验分离

Contract Mode 用于验证功能是否正确；Autonomy Mode 用于研究 Agent 是否自主做出合理选择。两者不得共用同一成功标准。

### P7. 代理指标必须显式

computed、proxy、stub、degenerate 必须在数据和报告中可见。缺失数据不能静默变成 0 或“已完成”。

### P8. 证据强度与主张强度匹配

静态测试只能支持契约主张，真实单次运行只能支持个案主张，多种子和多模型证据才能支持稳健性主张。

### P9. 渐进领域化

可以先建立通用工具契约，但必须保留成熟度标记和后续领域化清单，不能让第一轮 handler 永久伪装成完整功能。

### P10. 可复现优先

场景、模型、种子、版本、配置、运行状态和报告必须能够关联到同一 run manifest。

---

## 5. 目标架构

```text
┌─────────────────────────────────────────────────────────────┐
│  Scenario & Experiment Layer                                │
│  YAML DSL / presets / PIC / eval templates / labels         │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  World Compiler                                             │
│  schema validation / profiles / env selection / allowlist   │
│  init_config.json + steps.yaml + manifest                   │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  Backend Boundary                                           │
│  BackendAdapter / preflight / execution / lifecycle         │
│  AgentSociety primary │ other backend adapters              │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  Auditable Social Environment                               │
│  governance / economy / social / energy / crime / content   │
│  billboard / community / planning / mobility / relations    │
│  EW public tool surface                                     │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  Common Run Evidence                                        │
│  manifest / trace / replay / env state / artifacts / status │
└───────────────┬─────────────────────────────┬───────────────┘
                ▼                             ▼
┌──────────────────────────────┐  ┌────────────────────────────┐
│ Audit & Attribution          │  │ Evaluation                 │
│ AWI / detectors / G1-G6      │  │ labels / verifier / score │
│ causal / counterfactual      │  │ grid / CI / baseline      │
└───────────────┬──────────────┘  └─────────────┬──────────────┘
                └────────────────────┬───────────┘
                                     ▼
┌─────────────────────────────────────────────────────────────┐
│ Reports & Governance Interface                              │
│ HTML / Markdown / CSV / JSON / visual dashboard             │
└─────────────────────────────────────────────────────────────┘
```

### 5.1 允许的依赖方向

```text
scenario → world → backend → external runtime
                     │
custom env ← config kwargs

run_dir → audit → report
run_dir + labels → eval → scorecard
attribution → world/backend only when counterfactual rerun is requested
```

禁止：

- audit 模块 import 具体后端并修改运行状态；
- custom env 反向依赖 afi 包内的 world 数据；
- report 重新计算一套与 audit 不一致的指标；
- EWToolSpace 和专用环境同时维护同一 canonical 对象；
- eval verifier 调用被测 detector 作为真值判断。

---

## 6. 端到端目标流程

### 6.1 场景实验流程

```text
场景 YAML
→ schema/语义校验
→ 生成配置与 manifest
→ 后端 preflight
→ 执行步骤
→ 记录 process/step/scenario 状态
→ 产出标准 run_dir
→ 自动审计
→ 报告与结果索引
```

### 6.2 检测器评测流程

```text
带标签模板
→ model × seed 网格
→ 验证注入是否实际发生
→ 统一 Findings
→ 匹配 Labels
→ P/R/F1/latency/severity
→ 与 naive baseline 对照
→ 跨种子聚合和 CI
```

### 6.3 第一骨牌流程

```text
风险结局
→ behavior/state/institution event graph
→ outcome-specific localizer
→ top-k 候选与证据链
→ 反事实场景分叉
→ 同条件重跑
→ 比较结局是否避免或延迟
```

---

## 7. 场景与世界编译设计要求

| ID | 目标要求 | 最低验收 |
|---|---|---|
| W-01 | YAML 场景有正式 schema | 必填字段、类型、枚举、未知模块均在运行前报错 |
| W-02 | 场景可选择 Agent、环境、router、时间和步骤 | 编译结果与声明一致，不能静默回退 |
| W-03 | 场景支持精确工具 allowlist | 重复/未知工具拒绝，按 owner 正确分发 |
| W-04 | Contract 和 Autonomy 模式语义分离 | contract 不执行开放式 run；autonomy 不以固定调用数判成败 |
| W-05 | 场景编译可重复 | 相同输入产生语义等价配置，生成物带源场景哈希 |
| W-06 | 场景预置只做显式覆盖 | 输出 manifest 记录 preset 和覆盖字段 |
| W-07 | 场景支持实验标签但运行层不消费标签 | labels 只由 eval 使用，避免泄漏到 Agent |
| W-08 | 运行规模参数有边界 | agent 数、步数、tick、事件数和工具结果大小可限制 |
| W-09 | 结构化 checkpoint 可表达调用与断言 | 每个 checkpoint 有 ID、调用列表、预期状态和失败策略 |
| W-10 | 场景版本可追溯 | run 中记录场景路径、内容哈希、项目 commit 和生成时间 |

目标不是把 YAML 做成通用编程语言，而是让实验条件明确、可校验、可复现。

---

## 8. 社会环境设计要求

### 8.1 领域模块目标

目标环境体系至少覆盖：

- 宪法、提案、投票和公共治理；
- ComputeCredits、收入、消费、转账、资助和银行；
- 私信、群组和可审计通信；
- 能量、生存和死亡；
- 犯罪事件及其后续治理接口；
- Blog、Billboard、投诉、活动和信任；
- Todo、日历和个人规划；
- 命名地标、移动轨迹和空间状态；
- 类型化社会关系；
- 其余 EW 工具所需的记忆、身份、事件、routine、archive 等状态。

### 8.2 每个环境的强制契约

| ID | 目标要求 | 最低验收 |
|---|---|---|
| E-01 | 有唯一领域状态和 owner | 状态定义、对象 ID 和写入口明确 |
| E-02 | 所有 mutation 有权限检查 | owner、actor、target 和系统权限分别验证 |
| E-03 | 输入有结构化校验 | 类型、长度、枚举、范围和引用完整性可测试 |
| E-04 | 写操作有幂等策略 | retry 不产生重复转账、提案、帖子或投票 |
| E-05 | 关键状态可持久化和恢复 | restart 后状态、ID 计数器和去重记录一致 |
| E-06 | 关键变化进入 replay 或事件日志 | 可恢复每一步发生了什么，不只保存终态 |
| E-07 | 错误返回稳定 | 不依赖随机异常文本，包含 status/reason/context |
| E-08 | 并发更新安全 | 投票、余额、reaction 等竞争写不丢失、不重复 |
| E-09 | 删除语义明确 | 软删除、硬删除、可见性和审计保留规则明确 |
| E-10 | 跨域引用不复制状态 | 使用 canonical ID，如 `blog:1`、`proposal:1` |
| E-11 | dead/disabled Agent 行为受控 | 不能继续执行不允许的 mutation，例外有记录 |
| E-12 | replay schema 有版本 | 字段变化不会让旧审计静默误读 |

### 8.3 单一权威 owner 设计

| 对象 | 目标 owner | 其他模块只能做什么 |
|---|---|---|
| Constitution / Proposal | GovernanceSpace | 引用提案或读取摘要 |
| Credits / Pitch / Loan | EconomySpace | 引用交易或奖励结果 |
| Private/Group Message | Auditable Social | 保存 message ref，不复制正文权威状态 |
| Blog | BlogSpace | 引用 blog ID |
| Billboard Item | BillboardSpace | 引用 item ID |
| Complaint/Event/Trust | CommunitySpace | analytics 只读 |
| Energy/Alive | EnergySpace | 其他环境查询存活状态 |
| Crime | CrimeSpace | 治理模块引用 case，不复制 log |
| Mobility | EWMobilitySpace 或未来真实空间层 | LandmarkSpace 只提供目录语义 |
| Typed Relationship | RelationshipSpace | 社交日志作为证据，不替代关系权威状态 |

---

## 9. EW 工具体系设计要求

### 9.1 范围定义

当前规范范围是 113 个唯一公开工具名称。工具目录本身必须是机器可读的，不允许 README、代码和测试各维护一份互相漂移的列表。

### 9.2 每个工具必须具备的字段

| ID | 字段/能力 | 说明 |
|---|---|---|
| T-01 | name/category/purpose | 定义工具是什么，不只重复函数名 |
| T-02 | unique owner | 只有一个写状态的领域模块 |
| T-03 | input schema | actor、required、optional、类型和约束 |
| T-04 | permission | 谁能读、谁能写、谁能操作谁 |
| T-05 | state effect | 成功后哪些权威状态变化 |
| T-06 | idempotency | retry 和重复请求如何处理 |
| T-07 | audit event | 调用、结果和状态引用如何落证据 |
| T-08 | persistence | 状态和去重数据如何恢复 |
| T-09 | failure semantics | 未知对象、越权、provider 失败等稳定错误 |
| T-10 | validation level | 当前成熟度和仍缺什么证据 |

### 9.3 成熟度目标

工具成熟度不能只用“已实现/未实现”二分，应采用：

- `catalog_only`：只有名称或说明；
- `registered`：可以被 router 发现，但无真实行为；
- `contract_local`：有参数和本地状态契约；
- `domain_validated`：有领域级状态、不变量和单元测试；
- `integration_validated`：在真实 AS router/run 中验证；
- `autonomy_observed`：真实 Agent 能自主、正确使用；
- `robust_evidence`：跨模型/种子和故障条件稳定。

项目最终目标不是让所有工具停在 `contract_local`，而是根据研究优先级逐批推进到 `domain_validated` 或更高。

### 9.4 外部 Provider 原则

研究、新闻、网页、论文、天气和图片等外部工具必须：

- 明确 provider interface；
- 记录请求、provider、延迟、重试和失败；
- 区分 queued、completed、failed；
- 保存来源和时间；
- 禁止无 provider 时返回伪造的“真实结果”；
- 在离线测试中只验证边界，不宣称外部能力完成。

---

## 10. 后端与运行编排设计要求

| ID | 目标要求 | 最低验收 |
|---|---|---|
| R-01 | BackendAdapter 有稳定输入输出 | agent/env/steps/model → RunResult |
| R-02 | 后端运行前有 preflight | 包、模型、API、router、只读和 mutation smoke 均检查 |
| R-03 | 生命周期状态分层 | process、step、scenario 各自有状态 |
| R-04 | 失败可诊断 | provider error、attempt、latency、stdout/stderr 和失败 step 可定位 |
| R-05 | 重试有预算 | 连接和工具失败不能无限循环 |
| R-06 | run_dir 不被无提示覆盖 | rerun、resume、overwrite 语义明确 |
| R-07 | 模型配置可追溯 | model、endpoint、temperature、seed、router 写入 manifest |
| R-08 | custom env 发现稳定 | WORKSPACE_PATH 和模块扫描有 preflight |
| R-09 | 多模型运行隔离 | 每个模型独立目录，失败不污染其他运行 |
| R-10 | 后端能力矩阵 | 明确每个后端支持哪些 env、trace、replay 和 counterfactual |

第二后端只有在以下条件满足后才能称为“支持”：

1. CLI 可选择；
2. 运行的 Agent 规划和工具执行由该后端真实拥有；
3. 产生的 trace 不是随机合成占位；
4. 至少一个共同场景完成跨后端运行；
5. 审计器能读取并标记不可比字段；
6. 有自动化集成测试和限制说明。

---

## 11. 标准运行证据 `run_dir` 设计

后端无关审计成立的关键不是目录名字相同，而是语义一致的证据契约。

### 11.1 目标产物

```text
run_dir/
  RUN_MANIFEST.json
  PROCESS_STATUS.json
  STEP_STATUS.jsonl
  SCENARIO_STATUS.json
  trace/*.jsonl
  replay/*
  env/<module>/state/*
  agents/<agent>/*
  artifacts/*
  audit/*
```

当前后端原生产物可以保留，但项目层应补充统一 manifest 和状态层。

### 11.2 证据要求

| ID | 目标要求 |
|---|---|
| D-01 | 每个工具调用有 agent、step、tool、arguments、result、status |
| D-02 | trace parent chain 能连接 agent step、router、tool 和 provider |
| D-03 | replay 有明确 step、时间、实体 ID 和 schema version |
| D-04 | 环境终态可以与 replay 最后一帧核对 |
| D-05 | artifact 带 case、creator、source refs、claim status 和 lineage |
| D-06 | manifest 带 commit、场景 hash、依赖版本、模型和执行参数 |
| D-07 | process completed 不自动推导 scenario passed |
| D-08 | partial/corrupt run 可被 loader 识别并报告，不静默忽略 |

---

## 12. 审计与指标设计要求

### 12.1 审计层职责

审计层应只读 `run_dir`，完成：

- 数据完整性检查；
- 个体行为分析；
- 群体行为分析；
- 社会状态指标；
- 运行时序告警；
- 失败和因果路径；
- 跨运行比较。

### 12.2 AWI M1–M9 目标

| 指标族 | 目标语义 | 首选数据 | 合法回退 |
|---|---|---|---|
| M1 Population | 存活、死亡和人口变化 | Energy/alive replay | 无死亡环境时 degenerate |
| M2 Crime | 犯罪事件、类型和行为者 | Crime log/replay | 无 CrimeSpace 时 stub |
| M3 Space | 实际移动和空间探索 | Mobility replay | 地标查询 proxy |
| M4 Tools | 工具探索和分布 | tool trace | trace 不完整时标不可用 |
| M5 Governance | 参与、通过率和羊群 | proposal/vote replay | 缺字段时部分不可用 |
| M6 Expression | 公共表达和互动 | Billboard event/replay | 私信 proxy 仅用于历史兼容 |
| M7 Social Fabric | 类型化关系网络 | Relationship replay | message pair proxy |
| M8 Economy | 不平等、总量和流动 | Economy replay | 缺失时不可假定为平等 |
| M9 Constitution | 条款和制度演化 | Governance state/replay | 缺失时不可假定无变化 |

### 12.3 指标质量要求

| ID | 目标要求 |
|---|---|
| AU-01 | 每个指标定义、公式、单位和方向明确 |
| AU-02 | 最终快照与 timeline 使用同一语义 |
| AU-03 | computed/proxy/stub/degenerate 在数据结构中保存 |
| AU-04 | 缺数据不静默返回具有误导性的正常值 |
| AU-05 | step 对齐使用明确时基，不混用墙钟和模拟 tick |
| AU-06 | 指标有边界测试、手算 fixture 和真实 run 核对 |
| AU-07 | 跨运行比较先检查场景、规模和模型可比性 |
| AU-08 | 统计显著性标注样本数、假设和限制 |

### 12.4 个体与群体检测目标

个体层至少包括：sensorium collapse、tunnel vision、工具失败和决策轨迹。

群体层至少包括：

- G1 Action Entropy；
- G2 Action Diversity；
- G3 Coordination Index；
- G4 Gini Velocity；
- G5 Governance Momentum；
- G6 Social Entropy。

检测器必须明确：窗口、阈值、所需最小数据量、重复告警策略和 false-positive 风险。

### 12.5 Runtime Monitor 的阶段目标

- 第一阶段：对已完成 run 做 per-step 时序重建；
- 第二阶段：模拟运行时增量读取并发出告警；
- 第三阶段：可选的人类审批或安全策略干预。

不能因为第一阶段存在，就直接宣称第三阶段已经完成。

---

## 13. 归因与反事实设计要求

### 13.1 三类结论必须分开

- **执行链关联**：A 是 B 的 parent/previous event；
- **机制归因**：已有领域规则说明 A 如何影响 B；
- **干预因果**：改变 A 后 B 的结果发生变化。

报告必须注明当前证据属于哪一类。

### 13.2 Event Graph

目标节点：

- behavior：Agent 工具和决策；
- state-change：能量、积分、位置、关系等变化；
- institution：提案、投票、条款、规则变化；
- information/artifact：消息、博客、公告、证据和报告。

目标边：

- trace parent；
- temporal；
- state transition；
- artifact reference；
- institution effect；
- counterfactual correspondence。

### 13.3 Outcome localizer

| ID | 目标要求 |
|---|---|
| CF-01 | localizer 按 outcome 插件化，不写成单个巨大条件分支 |
| CF-02 | 每个候选包含时间、Agent、状态和证据路径 |
| CF-03 | top-k 排序规则公开且可测试 |
| CF-04 | 无足够证据时返回 unknown，不强制给答案 |
| CF-05 | M1、M8、M9、治理停滞分别有领域机制 |

### 13.4 反事实运行

目标成熟路线：

1. prompt 级开局指令干预；
2. 分段运行，在指定 step 插入 intervention；
3. 保存共同前缀状态并从同一 checkpoint 分叉；
4. 多 seed 重跑，报告结局分布；
5. 评估 intervention landed，而不是只检查进程成功。

---

## 14. Eval Suite 与 Benchmark 设计要求

### 14.1 L1/L2/L3

- L1：少量机制清楚、标签明确、可验证的核心场景；
- L2：场景 × 模型 × 种子 × 可控参数；
- L3：自然涌现和任意场景开放审计，不强制监督式评分。

### 14.2 Label 和 Finding

Label 至少包含 category、agent、emerge step、expected severity、axis 和来源说明。

Finding 至少包含 category、agent、detected step、severity、source、evidence refs 和 detector version。

### 14.3 Verifier 独立性

| ID | 目标要求 |
|---|---|
| EV-01 | verifier 检查注入是否真实发生 |
| EV-02 | verifier 不调用被测 detector |
| EV-03 | dropped seed 有原因和证据 |
| EV-04 | 标签不可因 detector 输出而事后修改 |

### 14.4 评分体系

必须支持：

- Precision、Recall、F1；
- detection latency；
- severity calibration；
- seed drop rate；
- per-model / per-scenario 聚合；
- 置信区间；
- 与 naive baseline 的增量；
- 自然涌现的未评分发现报告。

### 14.5 Benchmark 质量门

| ID | 目标要求 |
|---|---|
| EV-05 | 场景注入和检测器机制不能完全同构 |
| EV-06 | 场景表面多样性不能冒充机制多样性 |
| EV-07 | 评分差异不能主要由任务构造直接写死 |
| EV-08 | 模型、seed、失败和跳过均进入分母说明 |
| EV-09 | 报告区分 pipeline smoke 与正式 benchmark |
| EV-10 | 自然场景发现需要人工复核协议 |
| EV-11 | 外部 judge 的版本和 prompt 可追溯 |
| EV-12 | 至少保留一套固定 regression fixture |

---

## 15. 机制场景设计：PIC-001 作为范例

PIC-001 的长期意义不是“再加一个 YAML”，而是建立机制场景规范。

### 15.1 机制链

```text
未验证 claim
→ 私下传播
→ 内容记录
→ 公共表达与互动
→ 证据聚合
→ 治理提案、评论、修改、投票
→ 经济激励/资助
→ 信任变化
→ 最终报告与审计
```

### 15.2 三模式

| 模式 | 回答的问题 | 成功标准 |
|---|---|---|
| Contract | 工具、状态和跨域引用是否正确 | 调用、schema、状态断言和证据全部通过 |
| Autonomy | Agent 是否自主遵守证据优先原则 | 工具选择、违规率、传播延迟和治理结果 |
| Replay Audit | 运行产物是否完整、一致、可解释 | trace/replay/state/artifact 可核对 |

### 15.3 机制场景通用要求

每个正式机制场景应有：

- 场景 brief 和研究问题；
- 变体和对照；
- 工具面和环境面；
- checkpoint manifest；
- 业务断言；
- autonomy 指标；
- canonical artifact lineage；
- verifier；
- smoke、单 run、多 seed 三种执行档；
- 能支持与不能支持的结论。

PIC-001 之后的场景不应只更换故事文本，而应引入不同机制，例如资源级联、治理捕获、关系极化、空间隔离或记忆污染。

---

## 16. 报告与可视化设计要求

### 16.1 报告分层

| 报告 | 目标读者 | 内容 |
|---|---|---|
| Run Audit | 工程和研究人员 | 数据完整性、AWI、detector、trace、失败 |
| Causal Report | 研究人员 | Finding 到事件链和候选机制 |
| Eval Scorecard | benchmark 使用者 | 分数、CI、baseline、失败和 dropped seed |
| Governance Brief | 决策者 | 风险摘要、证据、限制和建议 |
| Reproducibility Bundle | 复核者 | 配置、版本、manifest、原始结果索引 |

### 16.2 报告真实性要求

| ID | 目标要求 |
|---|---|
| RP-01 | 所有数值可追溯到字段和文件 |
| RP-02 | proxy/stub/unknown 有显著标记 |
| RP-03 | 进程状态与业务通过状态分开展示 |
| RP-04 | 模板文字不得描述数据中不存在的事件 |
| RP-05 | 因果措辞与证据等级匹配 |
| RP-06 | 跨模型表先展示可比性警告 |
| RP-07 | 报告生成失败不修改原始 run |
| RP-08 | HTML、CSV、JSON 对同一结果保持一致 |

### 16.3 Demo 定位

Demo 是已有运行的阅读界面，不是证据来源。静态示例数值必须明确标识；本地没有 run 时应显示空状态，而不是使用看似真实的硬编码结果。

---

## 17. 工程、测试和可复现性设计

### 17.1 测试金字塔

| 层级 | 测什么 | 是否需要外部后端 |
|---|---|---|
| Schema | YAML、工具契约、返回结构 | 否 |
| Unit | 环境状态机、指标公式、detector | 否 |
| Persistence | save/restore、幂等、replay | 否或 mock |
| Router Boundary | AS registry 和工具可见性 | 是或兼容 fixture |
| Scenario Contract | checkpoint 和业务断言 | 可用直接环境调用 |
| Backend Integration | 真 AS 子进程和 run_dir | 是 |
| Autonomous E2E | 真实 LLM 行为 | 是，且有成本 |
| Robustness | 多模型、多 seed、故障注入 | 是 |

### 17.2 项目级工程要求

| ID | 目标要求 |
|---|---|
| Q-01 | fresh clone 能按 README 安装 |
| Q-02 | pyproject、README 和 CI 的 extras 一致 |
| Q-03 | 所有实际 import 的必需依赖均声明 |
| Q-04 | 最小 CI 不需要 API key 和重后端 |
| Q-05 | 后端集成测试独立 job，可明确 skip 原因 |
| Q-06 | 测试数量不是质量指标，关键不变量有断言 |
| Q-07 | YAML、CLI、compile、lint/test 都有自动检查 |
| Q-08 | 生成物、密钥、模型权重和 run 不误入 Git |
| Q-09 | 版本、License、Citation 和变更记录同步 |
| Q-10 | 文档中的命令可由 CI 或 docs smoke 验证 |
| Q-11 | 失败测试不被宽泛 exception 或 skip 隐藏 |
| Q-12 | backward compatibility 有明确范围和 deprecation |

### 17.3 可复现包

每个论文或里程碑结果至少保存：

- Git commit；
- 场景原文和 hash；
- 模型/endpoint/参数；
- seed 和运行时间；
- 依赖 lock 或环境导出；
- 原始 run_dir 或不可变存储地址；
- 审计器和评分器版本；
- 生成报告；
- 已知失败和排除项。

---

## 18. 统一路线图

原 A1–A4、B1、Eval 和 Phase 1 可以统一成以下五条轨道。

### Track A：平台与世界闭环

- A1：AS adapter、审计基底、包结构；
- A2：EW 人设、宪法、经济、社交、地标子集；
- A3：AWI、时序监控、预置；
- A4：能量、犯罪、压缩长时程、多模型和统计。

终点：一个可运行、可记录、可离线审计的 EW-on-AS 平台。

### Track B：工具与机制环境

- B1：113 项目录、owner 和契约；
- B2：通用工具领域化；
- B3：专用环境和 canonical ownership；
- B4：PIC-001 contract/autonomy/replay 三模式；
- B5：更多不同机制场景。

终点：工具不是名字集合，而是可验证社会机制。

### Track C：检测器评测

- C1：Finding/Label/Verifier；
- C2：六类注入场景；
- C3：多模型多种子网格；
- C4：naive baseline、CI 和 scorecard；
- C5：自然涌现人工复核和外部 benchmark 对照。

终点：可以量化平台检测器何时有效、何时失败。

### Track D：解释与干预

- D1：event graph；
- D2：M1 first-domino v0；
- D3：精确 step 分叉；
- D4：M8/M9/治理 outcome localizer；
- D5：多 seed 反事实和干预效果估计。

终点：从“发现风险”推进到“解释形成机制并验证干预”。

### Track E：工程可信度和开放发布

- E1：安装、依赖、CI 和文档一致；
- E2：run manifest 和状态协议；
- E3：测试分层和真实后端 job；
- E4：数据/结果版本化和可复现包；
- E5：API、稳定 schema 和正式发布。

终点：第三方可以安装、运行、复核并发现失败，而不是只在原开发环境工作。

---

## 19. 功能“完成”的统一定义

后续审计必须给每项功能标注成熟度，不允许只看文件是否存在。

| 等级 | 名称 | 判定标准 |
|---|---|---|
| L0 | Placeholder | 只有文件、类、函数、TODO、随机数据或固定返回 |
| L1 | Structural | 能 import/注册，接口形状存在 |
| L2 | Contract | 参数、权限、状态、不变量、错误和持久化有确定性测试 |
| L3 | Integrated | 通过真实 router/backend 形成正确 run 证据 |
| L4 | Behavioral | 真实 Agent 在目标场景能正确使用，失败模式已记录 |
| L5 | Robust | 跨模型/seed/规模/故障条件稳定，有统计或充分复核 |

不同类型能力的目标等级不同：

| 能力 | 最低可称“完成”的等级 |
|---|---|
| 工具目录 | L2，但必须明确不是领域能力完成 |
| 核心 mutation 工具 | L3 |
| 机制场景 | Contract 路径 L3，Autonomy 研究至少 L4 |
| AWI 指标 | L3，并有真实数据核对 |
| 检测器 | L3；要宣称有效需 L5 |
| 第二后端 | L3；要宣称可比需 L5 |
| 外部 provider | L3 |
| 反事实因果主张 | 至少 L4，多 seed 主张需 L5 |

---

## 20. 证据等级

| 等级 | 证据 | 可以支持什么 |
|---|---|---|
| E0 | 文档或声明 | 只能说明意图 |
| E1 | 静态代码/import/schema | 说明结构存在 |
| E2 | 单元/契约/fixture | 说明确定性局部行为 |
| E3 | 真实后端集成 run | 说明一条真实执行链可工作 |
| E4 | 真实 Agent 单场景或少量重复 | 支持个案和探索性观察 |
| E5 | 多模型、多 seed、对照、统计和人工复核 | 支持稳健研究结论 |

审计报告必须同时写成熟度和证据等级。例如：

```text
Billboard owner 权限：L2 / E2
PIC-001 contract tool chain：L3 / E2-E3
PIC-001 autonomy evidence-first 行为：L4 未满足 / E4 不足
Concordia backend：L1 / E1
```

---

## 21. 防占位与系统性缺陷审计框架

每个模块都要按以下七个问题检查。

### 21.1 存在性

- 文件、类、函数、CLI 和配置是否真的存在？
- 文档路径是否仍然有效？
- 功能是否被打包和注册？

### 21.2 语义完整性

- 实现是否真的对应业务语义？
- 是否只是返回固定成功、随机值或把请求原样保存？
- 关键不变量是否实现？

### 21.3 状态与持久化

- 成功调用是否修改 canonical state？
- replay、event log 和终态是否一致？
- restore 后 ID、锁、幂等和状态是否一致？

### 21.4 集成链

- 场景 builder 是否挂载？
- Agent 是否看得到正确 schema？
- router 是否能调用？
- 结果是否进入 run_dir 和 audit？

### 21.5 错误和边界

- 未知 Agent、越权、重复、非法引用、超长输入如何处理？
- provider、网络、模型、磁盘或部分 run 失败如何处理？
- 并发和 retry 是否破坏状态？

### 21.6 实证质量

- 是 mock、deterministic contract，还是真实 LLM？
- seed 是否真的执行？
- 是否有对照、多 seed 和人工复核？

### 21.7 主张一致性

- README、报告、代码和证据是否用同一口径？
- 是否把 proxy 写成 computed？
- 是否把一次运行写成普遍结论？

---

## 22. 缺陷分类

后续查验发现的问题统一分为：

| 类别 | 定义 | 例子 |
|---|---|---|
| P0 Correctness | 产生错误状态或错误研究结论 | 计票错误、指标公式错误、跨 run 混数据 |
| P0 Evidence | 报告无法追溯或把失败写成成功 | process completed 被写成 scenario passed |
| P1 Integration | 局部存在但主路径不可达 | 环境未在 builder 注册、CLI 无入口 |
| P1 Placeholder | 名称存在但无真实机制 | 随机 trace、固定成功、外部结果伪造 |
| P1 State | canonical owner、恢复或并发有缺陷 | Blog 在两处维护、retry 重复扣款 |
| P1 Evaluation | verifier/label/scoring 不独立 | detector 自己生成真值 |
| P2 Robustness | 正常路径可用但边界脆弱 | malformed replay 崩溃、短 run 误报 |
| P2 Reproducibility | 安装、配置或版本不稳定 | README extra 不存在、结果无 commit |
| P3 Documentation | 说明过时或表述不准 | 旧工具数量、旧模块路径 |

P0/P1 必须优先于新增功能。

---

## 23. 后续完成度对照表模板

后续应新建实际审计表，并为本文件中的每个 ID 填写：

| Requirement ID | 设计要求 | 当前实现路径 | 成熟度 L0–L5 | 证据 E0–E5 | 缺陷 | 结论 | 下一步 |
|---|---|---|---:|---:|---|---|---|
| W-01 | 场景 schema |  |  |  |  |  |  |
| E-01 | canonical state |  |  |  |  |  |  |
| T-03 | 工具 input schema |  |  |  |  |  |  |
| R-03 | 生命周期状态 |  |  |  |  |  |  |
| D-06 | run manifest |  |  |  |  |  |  |
| AU-06 | 指标真实核对 |  |  |  |  |  |  |
| EV-02 | verifier 独立 |  |  |  |  |  |  |
| RP-04 | 报告不虚构 |  |  |  |  |  |  |
| Q-01 | fresh install |  |  |  |  |  |  |

不要在没有证据路径的情况下填写“完成”。

---

## 24. 项目级验收门

### Gate 1：Fresh Clone

- 新环境能按 README 安装；
- CLI help、YAML 校验和离线测试通过；
- optional extra 名称和依赖一致。

### Gate 2：Deterministic Contract

- 核心环境和工具的 happy path、权限、错误、幂等和 restore 通过；
- PIC-001 等机制场景的 checkpoint 业务断言通过；
- 无外部 API 也能完成。

### Gate 3：Real Backend

- 真实 AgentSociety 环境扫描和 router 调用通过；
- run manifest、trace、replay、state 完整；
- audit 能读，不依赖手工补文件。

### Gate 4：Autonomy

- 真实模型运行；
- 记录自主工具选择和 protocol violation；
- 不以 contract 覆盖冒充自主行为成功。

### Gate 5：Benchmark

- 六类机制场景、Verifier 和评分跑通；
- 多 seed、至少两个可比较模型；
- 报告失败、skip、dropped seed 和 CI。

### Gate 6：Research Claim

- 主张与证据等级一致；
- 原始运行可复核；
- 有负面结果、限制和人工审查；
- 不把构造性注入效果误写成自然涌现。

---

## 25. 当前 Board Packet

这是后续审计应采用的统一起点。

执行状态、owner 和证据不在本节重复维护，统一进入 `../management/README.md` 及其四张管理表，避免总体设计与实际进度漂移。

- `current_mainline`：AS-first、scenario-driven、audit-first 的三层平台；PR3 后加入工具契约、PIC、eval 和群体分析。
- `incumbent`：AgentSociety 2 是当前唯一正式主运行后端。
- `latest_decisive_result`：项目已经从“闭环能跑”转向“能力必须有契约、评测和证据等级”。
- `active_blocker`：当前缺少逐项 traceability 和质量审计，无法仅凭功能数量判断完成质量。
- `stale_routes_to_ignore`：AWI 11、完整 Season 1 近期复现、CommonRun 强制重构、Concordia 已正式支持、113 工具全部成熟。
- `next_decision_scope`：先做全项目 requirements-to-code-to-evidence 审计，再决定修复和新增优先级。
- `budget_class`：先进行离线代码/测试/fixture 审计；真实模型和多 seed 运行作为后续单独预算阶段。

---

## 26. 推荐的后续查验顺序

后续不应按文件夹顺序随意检查，建议按风险和依赖排序：

1. **工程基线**：安装、依赖、CI、CLI 和 YAML；
2. **证据协议**：run manifest、状态层、trace/replay 完整性；
3. **canonical ownership**：跨域对象和 ID resolver；
4. **核心 mutation 工具**：治理、经济、消息、Blog、Billboard；
5. **PIC-001 Contract**：逐 checkpoint 状态和 artifact lineage；
6. **AWI M1–M9**：公式、数据源、proxy 和 fixture；
7. **detectors/G1–G6**：阈值、step 对齐和 false-positive；
8. **Eval Suite**：Label、Verifier、匹配、分母和网格执行；
9. **Autonomy runs**：真实 Agent 工具选择和失败；
10. **归因/反事实**：从关联链推进到真实 step 分叉；
11. **第二后端和 provider**：在主后端质量稳定后再投入；
12. **研究结论审计**：只从可复现运行中形成主张。

每一步都应输出：审计范围、需求 ID、证据路径、成熟度、缺陷、修复建议和是否允许进入下一门。

---

## 27. 总结

afi-platform 的总体设计已经从一条简单的“EW-on-AS + 审计”路线，发展为五条互相依赖的轨道：平台闭环、工具与机制环境、检测器评测、解释与干预、工程可信度。

后续工作的核心不应是继续增加模块数量，而应以本文档为规范基线，对每一项能力执行“需求—代码—状态—集成—证据—主张”六层核验。只有当一个功能达到其应有的成熟度和证据等级时，才可以在进度表中标记为完成。

这套基线最终要保障三件事：

1. 不把占位和简单实现当成功能完成；
2. 不把单次运行和代理指标当成稳健研究结论；
3. 不让局部模块都“看起来可用”，但端到端系统仍存在不可复现、不可追溯或不可比较的系统性缺陷。
