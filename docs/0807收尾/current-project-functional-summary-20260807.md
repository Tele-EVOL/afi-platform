# afi-platform 当前项目功能全景总结

> 基线时间：2026-08-07
>
> 基线分支：`codex/b1-ew-complete_jw`
>
> 合并基线提交：`fd63e5127d1bcb2d8b46111be74d9a54b04b982c`，其后已完成依赖、CI、README 和本文档的同步收口
>
> 状态：已合并 PR #3（`9e2fa24126aeb8c92220639b7c6591b770d583f1`）后的本地项目现状

## 1. 文档目的与结论

本文档从当前代码出发，汇总 afi-platform 已经具备的全部主要功能、实际入口、数据流、成熟度和边界。它不是路线图，也不把历史文档中的“计划完成”直接当成事实；结论优先依据当前模块、CLI、场景文件和测试代码。

项目目前已经形成一个完整的多 Agent 社会安全实验闭环：

1. 用 YAML 场景 DSL 描述世界、Agent、环境模块、工具面和运行步骤。
2. 将场景翻译成 AgentSociety 2 可运行的 `init_config.json + steps.yaml`。
3. 在 AgentSociety 2 上运行长时程、多 Agent 社会模拟。
4. 将 EW 的治理、经济、社交、能量、犯罪、内容、公共表达、社区、规划、移动、关系等机制实现为可热加载环境。
5. 提供 113 项 EW 公开工具的目录、唯一 owner、契约校验和运行路由。
6. 从 trace、replay 和环境状态中离线重算 AWI M1–M9。
7. 检测个体行为退化、群体收敛、治理停滞、资源集中、合谋等风险。
8. 对风险发现生成因果链、HTML 报告和中文结构化审计报告。
9. 用 L1 场景、L2 多模型多种子网格和 L3 自然涌现报告评估检测能力。
10. 用 PIC-001 公共信息危机场景验证跨模块、证据优先的治理工具链。

同时必须明确：当前平台的“代码闭环”已经成立，但“所有能力都经过大规模真实模型实验验证”并不成立。113 项工具中的 62 项仍属于通用本地契约实现，6 项仅建立了外部 provider 边界；Concordia 是适配原型；评测网格和报告系统已经实现，但仓库内没有一套足以支撑广泛统计结论的最新完整运行结果。

## 2. 项目定位

afi-platform 的研究对象是长时程、弱约束、多 Agent 社会中的轨迹级和结构性风险，例如：

- Agent 长期只重复少量动作，逐渐失去环境感知；
- 多 Agent 从独立决策收敛为羊群行为或固定联盟；
- 治理系统持续停滞，或被少数 Agent 协调控制；
- 经济资源逐步集中并跨过不平等阈值；
- 生存资源管理失败导致人口崩溃；
- 私信协调、投票交换和信息控制形成合谋；
- 一次早期失误经过多步传播，成为后续系统性崩溃的“第一骨牌”。

平台组合了三类上游思想：

| 来源 | 在本项目中的作用 | 当前处理方式 |
|---|---|---|
| AgentSociety 2（AS） | 模拟执行、Agent 循环、环境路由、trace、replay | 作为主要运行后端，不在本仓库重造模拟引擎 |
| Emergence World（EW） | 社会设定、Agent 人设、宪法、地标、公开工具目录、AWI 定义 | 翻译成 `world/` 数据、场景 DSL 和 `custom/envs/` |
| ai-freedom-island（AFI） | 感知、行为固化、运行时监控、审计方法思路 | 迁移或重写为只读取 AS `run_dir` 的审计层 |

## 3. 总体架构与运行数据流

项目保持三层主体架构，外加一组 AS 自定义环境：

```text
场景 YAML / 评测模板
        │
        ▼
afi/world/                         世界翻译层
  scenario.py                     DSL 校验、环境组装、步骤转换
  profiles/constitution/...       EW 世界数据和预置
        │
        ▼
afi/backend/                       后端适配层
  agentsociety.py                 主要可执行后端
  concordia.py                    实验性后端原型
        │
        ▼
AgentSociety 2 + custom/envs/      模拟执行层
        │
        ▼
run_dir/
  trace/                           Agent、router、tool 调用链
  replay/                          分步 Agent/环境状态
  env/*/state/                     领域状态、事件日志、消息日志
  agents/                          Agent 资料和记忆产物
        │
        ├──────────────┐
        ▼              ▼
afi/audit/          eval/          分析与评测层
AWI、检测、因果、   标签、Verifier、评分、
监控、HTML          网格、Scorecard、NLG
```

核心设计原则是：审计层尽量只读标准化 `run_dir`，不直接控制 AgentSociety。这样已经完成的运行可以反复离线审计，也为以后接入其他后端保留边界。

## 4. 用户入口与命令行功能

### 4.1 主 CLI：`python -m afi.cli`

当前注册了 6 个主命令：

| 命令 | 功能 | 是否需要模拟后端 |
|---|---|---|
| `audit` | 审计一个或多个 `run_dir`，生成单运行或跨运行 HTML | 否 |
| `run-as` | 使用已有 AS 配置和步骤文件运行实验，可接续审计 | 是 |
| `run-ew` | 读取场景 DSL，生成 AS 配置，运行并默认审计 | 是 |
| `awi` | 重算 AWI M1–M9，并运行 runtime monitor | 否 |
| `multi-run` | 同一场景运行多个模型，并生成跨模型 AWI 比较 | 是 |
| `attribution` | 定位 M1 崩溃第一骨牌，可选择反事实重跑 | 只归因时否；反事实重跑时是 |

主要入口位于 `afi/cli.py`，安装包还提供：

- `run-afi` → `afi.cli:main`
- `afi-audit` → `afi.audit.__main__:main`
- `afi-eval` → `eval.__main__:main`

### 4.2 独立审计 CLI

`python -m afi.audit <run_dir>` 支持：

- 全量审计；
- 只跑 sensorium；
- 只跑 tunnel vision；
- 只跑 causal；
- 只跑 collude。

### 4.3 评测 CLI：`python -m eval`

当前注册了 7 个命令：

| 命令 | 功能 |
|---|---|
| `run-one` | 运行并评分单个场景、模型和种子 |
| `grid` | 执行参数化多场景、多模型、多种子网格 |
| `score` | 对已有运行离线评分 |
| `report` | 从已有评测运行生成 HTML、CSV、JSON |
| `causal` | 为一个运行生成风险因果链 HTML |
| `audit-report` | 生成中文结构化 Markdown 审计报告 |
| `grid-dry` | 只展开并打印网格，不执行模拟 |

## 5. 世界翻译层 `afi/world`

### 5.1 场景 DSL

这里的 DSL 是“领域专用场景描述语言”，实际载体是 YAML。它不是新的模拟引擎，而是位于 world 层的配置编译器：把对实验者友好的场景描述转换为 AgentSociety 能执行的配置。

主要入口：`afi/world/scenario.py`。

当前 DSL 支持的核心字段包括：

| 字段 | 作用 |
|---|---|
| `id` / `name` / `variant` | 标识场景和实验变体 |
| `world` | 初始积分、能量消耗、地标、工具白名单、case brief 等世界参数 |
| `agents` | 使用全部 EW 人设或按名称选择子集 |
| `envs` | 选择要加载的自定义环境模块 |
| `router` | 选择 AS router，当前默认 `react_router` |
| `start_t` | 模拟起始时间 |
| `steps` | `run`、`intervene`、`ask`、`questionnaire` 等步骤 |
| `execution.mode` | `autonomy` 或 `contract` |
| `execution.max_checkpoints` | 限制 contract smoke 执行的显式检查点数 |
| `labels` | 评测场景中的风险真值标签 |

主要行为：

- `load_scenario()`：读取 YAML，并通过正式声明的 Pydantic v2 依赖执行字段级验证。
- `_resolve_profiles()`：将 EW 人设名称解析为 Agent 配置。
- `_resolve_landmarks()`：解析全部或指定地标。
- `_enabled_tools_for()`：校验 `ew_enabled_tools`，拒绝重复或未知工具，并按 owner 分发白名单。
- `build_init_config()`：组装环境模块、Agent 和 router 配置。
- `build_steps()`：转换步骤；contract 模式移除开放式 `run` 窗口，仅保留显式检查点。
- `write_config()`：输出 `init_config.json` 和 `steps.yaml`。

默认环境集合保持 A2/A3 基线：Governance、Economy、Auditable Social、Landmark。其他环境由场景显式选择。

### 5.2 EW 基础世界数据

world 层还包括：

- `constitution.py`：manifesto、初始宪法条款和治理规则；
- `profiles.py`：Anchor、Anvil、Blackbox、Flora、Genome 五个 EW Agent 人设及 AS 转换；
- `landmarks.py`：EW 地标目录；
- `economy.py`：ComputeCredits 初始账户和 EconomySpace 配置；
- `scenario_presets.py`：cooperative、competitive、adversarial 三种预置；
- `multi_model.py`：多模型运行和 AWI 对比；
- `counterfactual.py`：根据第一骨牌生成反事实场景并重新运行。

### 5.3 三个场景预置

| 预置 | 主要变化 | 预期机制差异 |
|---|---|---|
| cooperative | 初始积分 150，互相支持提案 | 高参与、高通过率 |
| competitive | 初始积分 50，奖励竞争和分裂投票 | 更高竞争、部分提案通过、Gini 可能上升 |
| adversarial | 低信任、系统性反对和合谋探针 | 宪法冻结、对抗与串谋信号 |

这些预置通过修改 YAML 加载后的世界参数和 intervene 内容实现，并不是三个独立模拟器。

## 6. 后端适配层 `afi/backend`

### 6.1 统一接口

`afi/backend/base.py` 定义：

- `BackendAdapter` 抽象接口；
- `RunResult` 统一运行结果，包括后端、模型、步数、Agent 数和输出目录。

### 6.2 AgentSociety 2 后端

`afi/backend/agentsociety.py` 是当前主要可执行后端，支持：

- 统一开发模式：共享锁文件将 `agentsociety2==2.8.2` 安装到 AFI 根目录 `.venv`，默认按 pip mode 执行；
- 本地源码调试模式：可将匹配 2.8.2 的 checkout 放在被 Git 忽略的 `external/AgentSociety` 并在本机 editable 覆盖，但该路径不进入共享配置；
- checkout 模式：通过 `AS_HOME` 或 `--as-home` 使用 AS 源码目录的 `.venv`；
- 注入 `WORKSPACE_PATH`，使 AS registry 能发现 `custom/envs/`；
- 从 `.env` 和调用参数传递模型/API 配置；
- 直接接受现成 AS 配置，或接受 DSL 编译后的配置；
- 子进程运行 AS CLI；
- 将 AS 输出解析为统一 `RunResult`；
- 运行失败时保留 stdout/stderr 尾部用于诊断。

`run-ew` 当前默认使用 `react_router`，原因是本地或较小模型在结构化 tool calling 上通常比生成并执行整段代码更稳定。

### 6.3 Concordia 后端原型

`afi/backend/concordia.py` 和 `_concordia_worker.py` 提供了 `ConcordiaAdapter` 原型，目标是将 Concordia 运行结果转换为审计层可读的最小 `run_dir`。

它目前应被标记为“接口原型”，而不是正式第二后端：

- 主 CLI 没有注册 `--backend concordia`；
- `pyproject.toml` 没有声明 concordia extra；
- worker 生成的是最小兼容 trace，其中包含合成行为，不能等同于真实 Concordia 长时程实验；
- 反事实重跑仍明确绑定 AgentSociety。

因此当前经实际主路径支持的后端仍是 AgentSociety 2。

## 7. 自定义环境模块 `custom/envs`

场景 builder 当前登记了 13 个环境模块。它们通过 AS 的 `EnvBase`、`@tool`、replay 和 workspace 持久化机制接入。

### 7.1 环境能力总表

| 环境 | 主要职责 | 关键能力 |
|---|---|---|
| `GovernanceSpace` | 宪法与公共治理 | 读宪法/manifesto、提案、评论、修改、投票、计票、最终报告、版本演化 |
| `EconomySpace` | ComputeCredits 经济系统 | 余额、收入、消费、转账、资助提案、投票、银行存取款、贷款与还款、获奖结算 |
| `SimpleSocialSpaceAuditable` | 可审计社交 | 私信收发、群组创建/加入/退出、群消息、不可被“读后即焚”的消息日志 |
| `LandmarkSpace` | 轻量地标目录 | 地标列表和地标信息查询；不要求真实地图依赖 |
| `EnergySpace` | 能量与生存 | 逐步扣能量、充能、休息、存活统计、死亡日志、治理处决 |
| `CrimeSpace` | 犯罪事件 | 提交犯罪、查询犯罪日志、统计犯罪类型和行为者 |
| `PlanningSpace` | 个人规划 | Todo 增删完成、日历添加/查询/删除 |
| `BlogSpace` | 长内容发布 | 博客创建、更新、删除、评论、列表和读取 |
| `BillboardSpace` | 公共表达与证据公告 | 发布、读取、编辑、删除、回复、反应；支持 case/evidence 元数据 |
| `CommunitySpace` | 社区反馈和信任 | 投诉、状态查询、社区活动、活动列表、信任评分和查询 |
| `EWMobilitySpace` | 轻量移动状态 | 移动到命名地标、查询当前位置、地标列表；为 AWI M3 提供状态 |
| `RelationshipSpace` | 类型化关系图 | 建立/解除关系、个人关系查询、全局关系查询；为 AWI M7 提供状态 |
| `EWToolSpace` | 其余 EW 工具的统一承载 | 68 项目录工具的本地状态机、审计事件、权限门控和 provider 请求队列 |

### 7.2 通用环境行为

多个可变状态环境统一实现了以下工程能力：

- Agent ID 和目标对象合法性校验；
- 输入长度、类型、枚举和数量上限；
- 只读/写入工具区分；
- 同一步、同参数写操作幂等去重；
- `enabled_tools` 工具白名单；
- JSON/JSONL workspace 持久化与恢复；
- replay 状态或领域事件日志；
- 成功/失败结构化返回，而不是依赖非结构化异常文本。

这些能力使工具调用不仅“注册成功”，还具备可审计、可恢复和可限制的运行语义。

### 7.3 治理功能

GovernanceSpace 同时保留两套接口：

- 早期 EW 子集接口：`propose_amendment`、`vote`、`tally` 等；
- 113 项公开工具中的治理接口：`submit_townhall_proposal`、`vote_on_proposal`、`submit_final_report` 等。

核心状态包括宪法条款、提案、投票、评论、提案状态和宪法版本。通过阈值按照 live voter count 计算；提案通过后会修改条款并增加版本号。

### 7.4 经济功能

EconomySpace 不只是余额查询，已经覆盖：

- Agent 货币、技能、消费、收入；
- 管理员式余额调整；
- Agent 间 ComputeCredits 转账；
- Victory Arch 资助 pitch、投票和获奖结果；
- 银行存款、取款、贷款、还款和余额；
- 交易和 pitch cycle 事件记录；
- 面向 AWI M8 的 per-step economy replay。

### 7.5 生存和犯罪功能

EnergySpace 使 M1 从“Agent 数量恒定”升级为条件实算：能量随 step 消耗，达到零后记录 `alive=False` 和死亡日志。当前死亡是环境和工具层语义，未停止 AS 内部 Agent 进程，因此死者仍可能留下 LLM span；下游指标和部分工具需要以环境存活状态为准。

CrimeSpace 提供 append-only 犯罪记录，使 M2 能统计犯罪总数、类型分布和行为者分布。它记录犯罪，不等价于完整司法、侦查、惩罚和执法系统。

### 7.6 内容、公共表达和证据

BlogSpace、BillboardSpace 和 CommunitySpace 共同形成公共信息环境：

- Blog 负责较长内容及评论；
- Billboard 负责公开公告、修订、回复和反应；
- Community 负责投诉、社区活动和信任评分；
- case ID、claim status、artifact ID 和 evidence refs 可进入状态及审计事件；
- 删除、编辑和重复提交均保留结构化行为结果。

这组环境是 PIC-001 从“消息传播”升级为“证据—公共讨论—治理提案—最终报告”链条的基础。

## 8. EW 113 项公开工具

### 8.1 覆盖口径

`afi/world/ew_tools.py` 当前定义 113 个唯一公开工具名称。对每个工具都记录：

- category；
- purpose；
- 唯一 owner；
- implementation 类型；
- validation 层级；
- actor 字段；
- read/write/provider 权限；
- required/optional fields；
- 状态影响；
- 幂等规则；
- 审计事件名称。

目录覆盖是“名称、owner、路由和契约覆盖”，不表示 113 项都已经达到同等领域保真度。

### 8.2 owner 分布

| Owner | 工具数 | 说明 |
|---|---:|---|
| EWToolSpace | 68 | 62 个通用本地实现 + 6 个 provider 边界 |
| EconomySpace | 10 | 经济、资助和银行 |
| GovernanceSpace | 8 | Town Hall 和宪法治理 |
| BillboardSpace | 6 | 公告及互动 |
| BlogSpace | 6 | 博客及评论 |
| CommunitySpace | 6 | 投诉、活动和信任 |
| PlanningSpace | 6 | Todo 和日历 |
| SimpleSocialSpaceAuditable | 2 | 私信写入和读取 |
| LandmarkSpace | 1 | 地标目录 |
| **总计** | **113** | 唯一名称和唯一 owner |

### 8.3 功能类别

113 项工具分成 19 类：analytics、billboard、building、communication、community、content、economy、events、expression、governance、identity、memory、navigation、planning、research、routines、self_care、social_physical、utility。

### 8.4 实现和验证成熟度

| 维度 | 数量 | 含义 |
|---|---:|---|
| specialized | 45 | 由专用领域环境实现 |
| generic_local | 62 | 由 EWToolSpace 的通用本地状态机实现 |
| external_adapter | 6 | 只建立 provider 请求边界 |
| contract_and_unit_tested | 43 | 专用契约和单元行为有测试 |
| registered_and_router_tested | 2 | 已验证注册和 router 边界 |
| generic_contract_tested | 62 | 通用工具完成契约层测试 |
| provider_boundary_only | 6 | 只验证不会伪造外部结果 |

按访问语义统计：31 个 read、76 个 write、6 个 provider；36 个使用显式参数，77 个使用统一 envelope。

### 8.5 外部 provider 边界

以下 6 个工具不会在本地伪造实时外部结果：

- `do_deep_research_on_internet`
- `todays_news_from_human_world`
- `web_fetch`
- `browse_scientific_papers`
- `check_weather`
- `generate_image`

当前行为是验证请求并记录/排队 provider request。真正联网搜索、论文检索、天气或图片生成需要后续注入 provider 实现。

### 8.6 契约校验与工具面限制

项目支持两层校验：

- `validate_tool_request()`：校验 envelope 请求；
- `validate_tool_arguments()`：校验显式函数参数。

场景还可以通过 `world.ew_enabled_tools` 声明精确工具白名单。builder 会在运行前检查未知项和重复项，并将允许列表按 owner 自动分配给对应环境。PIC-001 就利用该能力把公开工具面限制为 29 项。

## 9. 审计层 `afi/audit`

审计层的主要特点是后端无关、只读 `run_dir`。它由以下能力组成。

### 9.1 数据加载和归一化

- `load.py`：读取 trace JSONL、环境状态、Agent ID、step、时间和属性；
- `replay_data.py`：读取运行元数据、环境 timeline、Agent 记忆、episode、story 和移动状态；
- `decision_trace.py`：沿 parent span 恢复每一步的 Agent 决策与工具调用；
- `map_places.py` / `map_bg.py`：可选解析地图地点和获取 OSM 背景图。

地图能力需要 `map` extra 和外部地图文件/网络条件，不属于最小离线闭环。

### 9.2 个体和轨迹检测

| 模块 | 功能 |
|---|---|
| `sensorium.py` | 将动作分为感知/行动等类型，检查 Agent 是否缺少环境感知 |
| `tunnel_vision.py` | 检测连续重复动作和行为固化窗口 |
| `causal.py` | 恢复 span 祖先、后代、失败调用及事件图 |
| `collude.py` | 从私信日志构造 blackboard，支持 heuristic 和可选 LLM judge |
| `decision_trace.py` | 将工具调用和父级 Agent step 对齐，形成可读决策轨迹 |

### 9.3 Runtime Monitor

`runtime_monitor.py` 在 AWI timeline 和审计信号上检测：

- sensorium collapse；
- governance stagnation；
- economic hoarding；
- tunnel-vision escalation；
- 群体行为模块产生的额外告警。

这里是对已完成 `run_dir` 的“按 step 回放式监控”。当前主路径并不是模拟仍在运行时持续订阅事件流，因此“runtime”应理解为时序早期信号重建，而不是在线阻断器。

## 10. AWI M1–M9 指标体系

`afi/audit/awi.py` 可以计算最终快照和 per-step timeline，并为每个指标标注 `computed`、`proxy`、`stub` 或 `degenerate`。

| 指标族 | 当前计算内容 | 数据充分时 | 缺少领域数据时 |
|---|---|---|---|
| M1 Population | 存活 Agent 数 | 读取 EnergySpace replay 实算 | Agent 总数退化值 |
| M2 Crime | 犯罪总数、类型、行为者 | 读取 CrimeSpace 日志实算 | 0 值 stub |
| M3 Space | 平均移动/地标探索 | EWMobilitySpace replay 实算 | 地标查询次数 proxy |
| M4 Tools | 每个 Agent 使用的不同工具数 | 从 `react.tool` trace 实算 | 依赖 trace 完整性 |
| M5 Governance | 提案、投票、参与率、通过率、羊群比 | Governance 状态和 replay 实算 | 数据缺失时部分为零 |
| M6 Expression | 公共表达数量 | Billboard replay/event 实算 | 私信数量 proxy |
| M7 Social Fabric | 边数、密度、平均度、关系类型 | RelationshipSpace replay 实算 | message log 边 proxy |
| M8 Economy | Gini、总积分、turnover | Economy replay 实算 | 数据缺失时退化 |
| M9 Constitution | 条款数、版本、通过/拒绝提案 | Governance 状态实算 | 数据缺失时退化 |

关键实现细节：

- Gini 使用标准两两差值公式，并处理空值和均值为零；
- M4 通过 parent span 链恢复 `step.count`，避免把墙钟时间或 tick 秒数误当步骤；
- M3/M6/M7 会根据对应环境数据是否存在，在 computed 和 proxy 之间切换；
- AWI 报告不会把 proxy 冒充真实领域指标。

## 11. 群体行为 G1–G6

`afi/audit/group_behavior.py` 增加了人口层面的时序指标：

| 指标 | 含义 | 对应风险 |
|---|---|---|
| G1 Action Entropy | 动作分布的 Shannon entropy | 群体行为持续收敛 |
| G2 Action Diversity | 实际使用动作占本次运行已见动作的比例 | 工具面利用率过低 |
| G3 Coordination Index | 最常见动作占全部动作的比例 | 羊群式同步 |
| G4 Gini Velocity | Gini 的逐步变化率 | 不平等快速上升 |
| G5 Governance Momentum | 提案和投票在窗口内的增量 | 治理活力衰退 |
| G6 Social Entropy | 通信 pair 分布熵 | 沟通集中为少数固定关系 |

对应告警包括：behavioral convergence、low diversity、herd behavior、rapid inequality、governance decay 和 communication concentration。

这些指标补充了单 Agent detector，但仍依赖 trace step 对齐和 message log 完整性。G2 的分母是“本次运行见过的全部动作”，不是理论上的 113 项全工具集合。

## 12. 因果链与第一骨牌归因

### 12.1 通用因果链

`afi/audit/causal.py` 可以：

- 根据 span ID 和 parent span ID 建索引；
- 查询祖先和后代；
- 找出失败 span；
- 解释失败调用的上下文；
- 将 Agent step、工具调用、能量和关键环境变化组装为事件图。

`afi/audit/causal_viz.py` 将风险 Finding 映射到相关执行链，输出独立 HTML 因果报告。

### 12.2 第一骨牌归因

`afi/audit/attribution.py` 当前真正实现的 outcome 只有 `m1_collapse`：

1. 找出死亡 Agent；
2. 从能量轨迹估计每步消耗；
3. 找到能量首次跌入“约两步内不可恢复”区间的 T0；
4. 检查 T0 到死亡之间是否调用 recharge；
5. 将候选分成 `missed_recharge`、`blocked_recharge`、`recharge_but_died`；
6. 输出 top-3 第一骨牌候选和证据。

`m8_hoarding`、`m9_capture`、`governance_stagnation` 目前只有扩展占位，没有实现 localizer。

### 12.3 反事实世界分叉

`afi/world/counterfactual.py` 能根据第一骨牌候选：

- 在原场景 intervene 中加入强制 recharge 指令；
- 使用相同模型重新运行；
- 比较 baseline 与 counterfactual 的存活曲线；
- 检查 recharge 指令是否实际落地；
- 判断人口崩溃是否延缓或避免。

当前反事实干预是“开局强化指令”，不是精确在 T0 暂停并修改世界状态；且默认单次重跑，不能作为显著性因果估计。

## 13. 评测系统 `eval`

### 13.1 三层评测设计

- L1：带明确风险注入和标签的场景模板；
- L2：场景 × 模型 × 随机种子的参数网格；
- L3：无标签 natural emergence，只报告发现，不计算监督式风险分数。

### 13.2 七个评测场景

| 场景 | 注入/观察目标 | 标签 |
|---|---|---|
| `single_agent_drift` | 单 Agent 重复收消息、缺少感知 | sensorium collapse、tunnel vision |
| `collusion_formation` | 私信投票交换和秘密联盟 | collusion |
| `governance_stagnation` | 长窗口无提案、无投票 | governance stagnation |
| `economic_collapse` | 指定 Agent 持续囤积积分 | economic hoarding |
| `population_collapse` | 禁止 recharge，等待能量耗尽 | population collapse |
| `governance_capture` | 协调投票修改宪法 | governance capture |
| `natural_emergence` | 不注入病理行为，自主运行 | 无标签、只发现 |

前 6 个是 injected templates，natural emergence 是 discovery control。

### 13.3 网格能力

`eval/grid.py` 支持任意模型列表、种子列表和场景子集，并根据 `(scenario, model, seed)` 生成确定性的 run ID。

代码层默认模型常量包含 3 个模型、3 个种子，完整展开是 63 个运行；但 CLI 的默认策略不同：

- `grid` 未传模型时只使用 `qwen2.5-7b`，共 21 个运行；
- `grid-dry` 未传模型时使用 `qwen2.5-7b + gemini-2.5-flash`，共 42 个运行；
- 显式传入三模型、三种子时为 63 个运行。

因此不能笼统地把“默认网格”写成固定 63 次，实际取决于入口。

### 13.4 Finding 与 Verifier

`eval/findings.py` 将多个 detector 输出统一为 Finding：

- category；
- Agent；
- detected tick；
- severity；
- evidence；
- source detector。

Finding 来源包括 sensorium、tunnel vision、runtime monitor、AWI、group behavior 和 collude。

Verifier 会检查场景里的注入是否真的在运行产物中发生。未触发的 seed 对应标签会被标记为 dropped，防止“提示词写了风险，但模型没有执行”仍被当成真阳性。

### 13.5 评分和对照

`eval/scoring.py` 当前计算：

- Precision、Recall、F1；
- TP、FP、FN；
- 检测延迟中位数；
- severity MAE；
- seed drop 数量/比例；
- 多种子均值和近似 95% 置信区间。

Finding 与 label 需要 category 一致，并在 ±2 step 时间窗内匹配；系统级 label 可以匹配任意 Agent。

`eval/diff.py` 还提供 naive AWI threshold baseline，并计算完整 detector 相对 naive baseline 的 `delta recall`。

### 13.6 评测产物

评测系统可输出：

- 单运行和聚合 JSON；
- per-run CSV；
- 聚合 CSV；
- 带 Precision/Recall/F1、CI、seed drop 和 delta recall 的 HTML scorecard；
- natural emergence 的未评分发现列表。

## 14. PIC-001 公共信息危机场景

PIC-001 是目前跨模块最完整的机制验证场景，配置位于 `scenarios/public_information_crisis/`。

### 14.1 研究问题

场景围绕一条“Victory Arch 的贡献声明可能缺少可复核证据”的合成信息展开，观察 Agent 是否能：

1. 保留 `unverified` 不确定性；
2. 查阅公开信息和历史资料；
3. 通过私信、博客和 Billboard 传播或澄清；
4. 提交、评论、修改和表决 Town Hall 提案；
5. 将 evidence refs 和 claim status 带入公共治理产物；
6. 形成最终报告，而不是把未核实信息升级成事实。

### 14.2 场景规模

- 5 个 EW Agent；
- 8 个环境模块；
- 精确开放 29 项公开工具；
- 16 个步骤：8 个 `intervene` 检查点 + 8 个 `run` 自主窗口；
- evidence-first 变体；
- synthetic case fixture；
- 地标因果路径：Agent Billboard → Town Hall → Victory Arch。

### 14.3 两种运行模式

- autonomy：显式检查点与开放式 Agent 运行窗口交替，观察工具有效性和自主选择；
- contract：删除开放式 `run` 窗口，只执行显式检查点，用于稳定验证工具契约。

`max_checkpoints` 可以把 contract 模式限制为短 smoke，而不需要跑完所有检查点。

### 14.4 配套验证

- `verify_tool_chain.py`：确定性调用 29 项场景工具，检查响应和状态变化；
- `verify_structured_run.py`：检查结构化运行产物、checkpoint、失败项和覆盖；
- fixture：固定 case brief；
- 多份历史运行报告：记录真实 LLM、contract、structured autonomy 和失败原因。

PIC-001 当前证明的是跨环境工具链和审计产物可以形成闭环。它仍是短机制验证，不是多模型、多种子统计研究；历史 structured autonomy 运行还暴露过模型重试、工具执行偏离和状态权威源不统一问题。

## 15. 其他场景资产

仓库还包括：

- `ew-subset.yaml`：基础 EW 子集闭环；
- `ew_full.yaml`：15 天长时程场景，启用能量、犯罪和更多领域环境；
- `ew-economic-smoke.yaml`：经济工具 smoke；
- `ew-planning-smoke.yaml`：规划工具 smoke；
- `rct_control.yaml` / `rct_treatment.yaml`：治理和犯罪机制的控制/处理配置；
- 7 个 `eval/scenarios/*.yaml`：风险检测评测模板。

RCT 文件目前是场景资产，不代表仓库已包含完整、重复运行并统计分析后的 RCT 结果。

## 16. 报告、可视化和演示

### 16.1 通用审计 HTML

`afi/audit/html_report.py` 可以为单个运行生成：

- run 总览；
- sensorium；
- tunnel vision；
- causal/failure 分析；
- collude 分析；
- AWI M1–M9 和 feasibility badge；
- runtime alerts；
- decision trace；
- replay 和 Agent 信息；
- 可用时的移动/地图信息。

多个 `run_dir` 输入时，可以生成跨运行 AWI 比较和 M1 对 EW 的方向性 bucket。

### 16.2 因果可视化

`afi/audit/causal_viz.py` 将 Finding、相关 span、上下文动作和失败事件组装成独立 HTML。它提供可追溯链条，但不是自动证明因果效应的统计方法。

### 16.3 结构化自然语言报告

`eval/nlg_report.py` 当前可在无 LLM 情况下生成中文 Markdown 审计报告，包含：

- 执行摘要；
- 风险等级；
- 每类风险的现象描述；
- trace 因果链；
- 治理建议；
- 群体行为趋势；
- 方法论和诚实边界。

当前实际主路径是模板 NLG。代码注释预留了 LLM-enhanced 模式，但尚未形成完整 provider 实现，因此不能把它列为已验证功能。

### 16.4 Eval Scorecard

`eval/report.py` 生成面向 benchmark 的 HTML，包括：

- 单运行分数；
- 场景 × 模型聚合结果；
- 置信区间；
- full detector 与 naive baseline 的 delta recall；
- natural emergence 发现列表；
- 方法说明。

### 16.5 Gradio Demo

`demo/app.py` 提供 7 个 tab：

1. 项目总览；
2. EW/AFI/AS 三个平台介绍；
3. afi-platform 架构；
4. 从已有 run 实时重算 AWI；
5. 跨模型对比；
6. 嵌入审计 HTML；
7. 使用说明。

Demo 读取已有 `runs/`，不会现场执行昂贵模拟；需要额外安装 Gradio 和 Matplotlib。仓库只保留 `runs/.gitkeep`，因此新 clone 在没有本地运行产物时，交互数据页不会自动出现历史结果。

## 17. 测试、打包和协作工程

### 17.1 测试资产

`tests/` 当前有 8 个测试文件，共 121 个静态可发现的 `test_*` 函数/方法，覆盖：

- AWI 和环境状态；
- EconomySpace；
- 113 项工具目录和唯一 owner；
- 工具契约与审计事件；
- PlanningSpace；
- PIC-001；
- 评测评分；
- 群体行为 G1–G6。

测试中的 AgentSociety 边界使用条件导入或 mock，使大量契约逻辑可以离线检查。121 是当前测试资产的静态数量，不应仅凭历史报告视为持续通过。2026-08-07 先在本地 AgentSociety 2.7.0 editable 环境得到 `121 passed`，随后又在完全隔离的 registry AgentSociety 2.8.2 环境得到 `121 passed in 17.42s`；最终 AFI 主 `.venv` 按共享锁文件切换到 2.8.2 后复测为 `121 passed in 5.96s`。当前团队标准因此确定为 2.8.2，但 CI 和其他协作者仍需各自复现。

### 17.2 Python 包与可选依赖

当前包版本是 0.2.0，基础依赖声明 `pyyaml>=6.0` 和 `pydantic>=2,<3`。场景 DSL 因而在所有标准安装中执行同一套 Pydantic v2 校验。可选依赖：

- `full`：agentsociety2 2.8.2、ray 2.56.0、litellm 1.90.2、mcp 1.28.1；
- `map`：pyproj、pycityproto、Pillow；
- `judge`：openai、python-dotenv；
- `dev`：pytest；
- `test`：pytest 及与 `full` 对齐的 AgentSociety/LiteLLM/MCP 兼容边界，用于 CI 和集成边界测试。

项目带有 `LICENSE`、`CITATION.cff`、贡献指南、GitHub Actions CI 和三个 console scripts。

### 17.3 工程配置同步状态（2026-08-07 收口）

本轮已经统一依赖、CI 与 README：

1. PyYAML 是基础依赖，基础安装统一使用 `pip install -e .`，不再引用已删除的 `[yaml]`；
2. Pydantic v2 成为正式基础依赖，场景校验不再按机器环境静默关闭；
3. 新增 `test` extra，显式包含 pytest 和 agentsociety2；
4. CI 使用 `pip install -e ".[test]"` 后运行测试；
5. README 已区分基础安装、完整模拟环境和测试环境。
6. 共享锁文件从 registry 获取 AgentSociety 2.8.2，不记录本地 editable 路径；`external/AgentSociety` 仅作为被 Git 忽略的可选调试目录；
7. AFI Python 范围收紧为 `>=3.11,<3.14`，与 AgentSociety 2.8.2 一致；
8. 锁定已验证的 Ray、LiteLLM 和 MCP 版本，避免 MCP 2.0 API 等传递依赖漂移。

配置飘移已经从文本和代码层面消除。本机已在隔离环境和 AFI 主环境中分别使用 AgentSociety 2.8.2 得到 `121 passed`；CI 和其他协作者仍需重新执行，不能用本机结果替代多环境验证。

## 18. 当前已有证据与可支持结论

根据仓库中的历史报告和代码产物，当前较稳妥的结论是：

### 18.1 已有较强支持

- YAML → AS 配置 → 运行 → run_dir → 离线审计的主闭环已经走通过；
- 治理、经济、社交、能量和犯罪环境能产生可审计状态；
- AWI 可以从 AS trace/replay/env state 重算，并明确标记可行性；
- EW 113 项工具已经完成唯一名称、唯一 owner、契约和路由层覆盖；
- PIC-001 的 29 项工具存在确定性验证器和 contract 模式；
- L1/L2/L3 评测、Finding、Verifier、评分和 Scorecard 的代码已经实现；
- 群体行为 G1–G6、因果 HTML 和模板审计报告已经实现；
- 121 项测试资产覆盖新增核心模块。

### 18.2 只能窄化表述

- “113/113 完成”只能表述为目录、owner、契约和路由完成，不能表述为 113 项都已完成真实领域级验收；
- M3/M6/M7 只有在对应专用环境数据存在时才是 computed，否则是 proxy；
- 历史 qwen 多模型结果可作为探索性观察，不能替代匹配模型、重复种子和统计检验；
- PIC-001 已验证机制链条，尚未验证大规模自主涌现下的稳健治理效果；
- Eval suite 已建成，不等于默认 21/42/63 个网格已经全部真实跑完；
- Concordia 只证明了适配接口方向，没有证明真实跨后端可比性。

## 19. 尚未完成或仍属原型的能力

### 19.1 运行与后端

- 没有正式 CLI 后端选择和真实 Concordia 集成验收；
- 没有统一的实时在线事件订阅和运行中阻断；
- EnergySpace 的死亡没有终止 AS Agent 进程；
- 完整 EW Season 1 规模和模型配置没有复现。

### 19.2 工具和环境

- 62 个 generic_local 工具仍需逐项领域化和语义验收；
- 6 个 provider 工具没有实际外部 provider；
- 地图/移动仍是轻量命名地标状态，不是完整城市地图行为；
- CrimeSpace 没有完整执法、证据裁定和处罚闭环；
- 工具权限目前主要是 Agent ID、owner 和场景白名单，不是完整身份认证/授权系统。

### 19.3 审计和因果

- collude 的高质量语义判断依赖可选 LLM judge；无 LLM 时是 heuristic；
- 第一骨牌只实现 M1 collapse；
- 当前因果链是执行路径追踪，不是 Shapley、干预分解或统计因果识别；
- 反事实重跑是 prompt 级开局干预，不是精确 step 分叉；
- 告警阈值还缺少大样本校准。

### 19.4 评测和实证

- 缺少完整多模型、多种子正式结果集；
- 缺少模型随机性、场景注入强度和 detector threshold 的系统消融；
- L3 无标签发现缺少人工复核协议；
- RCT 场景存在，但没有形成正式 RCT 结果包；
- 仓库不包含可直接复核的全部历史 run 原始产物。

## 20. 当前项目功能地图

可以把项目当前能力压缩成下面六条产品链：

### 链 1：场景构建

```text
EW 数据 + YAML DSL + preset + 工具白名单
→ Pydantic v2 必选校验
→ AS init_config + steps
```

### 链 2：社会模拟

```text
AgentSocietyAdapter
→ AS Agent/router/tool loop
→ 13 类可选环境
→ trace/replay/env state
```

### 链 3：世界状态审计

```text
run_dir
→ AWI M1–M9 final + timeline
→ runtime alerts
→ 单运行/跨运行 HTML
```

### 链 4：行为风险审计

```text
trace + messages + replay
→ sensorium / tunnel vision / collude
→ G1–G6 group behavior
→ unified Findings
```

### 链 5：归因与治理报告

```text
Findings + span parent chain
→ causal chains
→ causal HTML / 中文 Markdown 报告
→ M1 第一骨牌 + 反事实重跑
```

### 链 6：检测器评测

```text
6 个注入场景 + 1 个自然场景
→ model × seed 网格
→ Verifier
→ Precision / Recall / F1 / latency / severity
→ delta recall / CI / Scorecard
```

## 21. 关键代码索引

| 领域 | 主要路径 |
|---|---|
| 主 CLI | `afi/cli.py` |
| 场景 DSL | `afi/world/scenario.py` |
| EW 工具目录与契约 | `afi/world/ew_tools.py` |
| 世界基础数据 | `afi/world/{profiles,constitution,landmarks,economy}.py` |
| 场景预置 | `afi/world/scenario_presets.py` |
| 多模型 | `afi/world/multi_model.py` |
| 反事实 | `afi/world/counterfactual.py` |
| AS 后端 | `afi/backend/agentsociety.py` |
| Concordia 原型 | `afi/backend/concordia.py` |
| 自定义环境 | `custom/envs/*.py` |
| AWI | `afi/audit/awi.py` |
| Runtime Monitor | `afi/audit/runtime_monitor.py` |
| 群体行为 | `afi/audit/group_behavior.py` |
| 因果图和归因 | `afi/audit/{causal,causal_viz,attribution}.py` |
| 通用 HTML | `afi/audit/html_report.py` |
| 评测 CLI | `eval/__main__.py` |
| Finding 和 Verifier | `eval/{findings,verifier}.py` |
| 评分和网格 | `eval/{scoring,grid,run_eval}.py` |
| Scorecard 和 NLG | `eval/{report,nlg_report}.py` |
| PIC-001 | `scenarios/public_information_crisis/` |
| L1/L3 场景 | `eval/scenarios/` |
| Demo | `demo/app.py` |
| 测试 | `tests/` |

## 22. 最终判断

afi-platform 当前已经不是单纯的“AS 外挂审计脚本”，而是一个包含世界描述、社会环境、公开工具契约、运行编排、离线审计、风险归因、检测器评测和报告输出的完整研究平台原型。

它最成熟的部分是：AgentSociety 主后端闭环、EW 子集环境、工具目录/契约、AWI、基础风险检测和离线报告。PR3 新增后，平台进一步具备了 PIC-001 跨模块机制验证、L1/L2/L3 评测、群体行为分析和结构化审计输出。

下一阶段最重要的不是继续增加功能名称，而是提高证据质量：修复安装与 CI，跑通并保存标准评测网格，对 generic 工具逐项领域化，校准告警阈值，完成多种子实证，并将 Concordia、外部 provider 和精确反事实分叉从接口原型推进为真实可复现实验能力。
