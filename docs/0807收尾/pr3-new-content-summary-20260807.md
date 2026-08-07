# PR #3 新增内容与当前代码对比总结

> 审阅日期：2026-08-07（Asia/Shanghai）
>
> PR：[Tele-EVOL/afi-platform #3 — Integrate EW tools, PIC-001, and platform extensions](https://github.com/Tele-EVOL/afi-platform/pull/3)
>
> PR 状态：已合并
>
> PR 基线：`Tele-EVOL/main@ab0f120`
>
> PR 头提交：`CharmingKillr/codex/integrate-pr1-pr2@9e2fa24`
>
> 当前本地基线：`codex/b1-ew-complete_jw@fd63e512`，其后已完成依赖、CI、README 和本文档的同步收口
>
> 审阅方法：以 PR 实际 Git diff、代码、配置和测试为主，PR 描述与整合文档仅作为辅助线索。

## 1. 结论摘要

PR #3 不是一次单点功能提交，而是一次“大分支整合”。它将三类已有工作汇总到同一条分支：

1. 当前本地分支已经具备的 B1 基础：EW 公开工具目录、经济工具和初版 `EWToolSpace`；
2. 之后继续发展的 EW 工具领域化与 PIC-001 公共信息危机场景；
3. 另一条平台扩展线中的 Eval Suite、群体行为审计、AWI M3/M6/M7、可选 Mobility/Relationship、Concordia 原型等能力。

相对当前本地分支，PR #3 的净变化为：

| 维度 | 数量 |
|---|---:|
| 变更文件 | 82 |
| 新增行 | 18,737 |
| 删除行 | 284 |
| 新增或扩展测试函数 | 121 个测试函数总量 |
| 可加载 YAML | 14 个 |
| PR 提交 | 1 个整合提交 |

按顶层目录统计，主要新增量为：

| 区域 | 文件数 | 新增 | 删除 | 主要内容 |
|---|---:|---:|---:|---|
| `custom/` | 15 | 5,292 | 162 | 新领域环境与旧环境契约强化 |
| `docs/` | 14 | 4,047 | 20 | PIC-001、工具矩阵、构建审计与整合记录 |
| `eval/` | 18 | 2,932 | 0 | L1/L2/L3 评测、评分、报告和 CLI |
| `afi/` | 10 | 2,516 | 37 | AWI、群体行为、因果可视化、Concordia、场景 DSL |
| `tests/` | 8 | 2,352 | 2 | 121 个离线测试函数 |
| `scenarios/` | 9 | 1,306 | 1 | PIC-001、Eval 和 RCT 场景 |

最重要的方向变化是：项目从“只有工具目录和平台闭环”前进到“有明确机制场景、工具契约、离线 benchmark harness 和群体级分析”。但本 PR 的主要证据仍是离线契约、确定性编排和 fixture；它没有新增真实 LLM 自主实验、真实地图、真实外部 Provider 或真实 Concordia 实验。

## 2. 与当前本地代码的关系

当前本地分支已经包含以下 B1 基础，因此它们不是 PR #3 相对本地的全新能力：

- 113 个 EW 公开工具名称目录；
- 初版 `EWToolSpace`；
- 扩展后的 `EconomySpace`；
- `ew_full.yaml` 中的 EW 工具环境；
- 初版工具目录与经济测试。

PR #3 对这些基础做了大幅深化：

- 从“101 个工具放在一个通用环境”改为“45 个工具分配给专用领域环境，68 个留在 `EWToolSpace`”；
- 将通用 handler 升级为更明确的权限、状态、幂等、事件日志和恢复契约；
- 建立工具 owner、模型可见 schema、required/optional 字段和验证成熟度登记；
- 增加一个 29 工具、跨 8 个环境的 PIC-001 场景；
- 加入完整的离线评测与审计扩展线。

因此，PR #3 不是简单覆盖本地 B1，而是以本地 B1 为底座进行领域拆分和平台整合。

## 3. EW 公开工具目录与契约体系

### 3.1 113 个公开工具的 owner 重分配

PR 中代码实际登记的 owner 分布如下：

| Owner | 工具数 | 定位 |
|---|---:|---|
| `EWToolSpace` | 68 | 剩余通用本地工具与外部 Provider 边界 |
| `EconomySpace` | 10 | ComputeCredits、交易、银行、pitch 和投票 |
| `GovernanceSpace` | 8 | 提案、评论、投票、终稿和宪法读取 |
| `BlogSpace` | 6 | Blog 创建、更新、删除、评论和读取 |
| `BillboardSpace` | 6 | 公共帖子、回复、reaction 和生命周期 |
| `CommunitySpace` | 6 | 投诉、社区活动和 trust |
| `PlanningSpace` | 6 | Todo 与 Calendar |
| `SimpleSocialSpaceAuditable` | 2 | `send_message`、`read_messages` |
| `LandmarkSpace` | 1 | `list_landmarks` |
| **合计** | **113** | 每个名称只有一个 owner |

EnergySpace 的 6 个工具和 CrimeSpace 的 3 个工具属于平台额外安全环境，不计入 EW 公开 113 个工具的分母。

### 3.2 工具成熟度分层

`afi/world/ew_tools.py` 不再只是名字列表，而是工具契约登记表。实际分类为：

| 验证等级 | 数量 | 含义 |
|---|---:|---|
| `contract_and_unit_tested` | 43 | 已有专用环境与较明确的领域契约 |
| `generic_contract_tested` | 62 | 有通用 handler、状态、边界、去重和恢复，但未逐工具完成精确领域语义 |
| `registered_and_router_tested` | 2 | 已注册和路由验证，独立行为断言仍较少 |
| `provider_boundary_only` | 6 | 只创建外部请求，不伪造结果 |

6 个 Provider 边界工具为：

- `do_deep_research_on_internet`
- `todays_news_from_human_world`
- `web_fetch`
- `browse_scientific_papers`
- `check_weather`
- `generate_image`

因此，PR 对“113/113”的口径进行了重要收窄：它表示目录、唯一 owner、路由与基础契约覆盖，不表示 113 项外部/领域能力全部真实在线。

### 3.3 通用契约强化

多个环境统一补充了以下行为：

- 成功与失败返回统一字符串 `status`；
- 失败结果携带 `reason`；
- 对未知 Agent、非法目标、自操作和越权操作做显式拒绝；
- 相同 step、相同参数的成功写操作幂等；
- 写事件进入 append-only 或有界事件日志；
- workspace checkpoint 保存领域状态与去重状态；
- restore 后重建异步锁等运行时对象；
- replay 使用单调 step，而不是隐式文件顺序；
- 工具公开 schema 与真实 Python 签名做 parity 检查；
- 区分 `agent_id + request` envelope 和显式 typed 参数。

这些变化覆盖或修改了 `EnergySpace`、`CrimeSpace`、`GovernanceSpace`、`EconomySpace`、`LandmarkSpace`、`SimpleSocialSpaceAuditable` 和 `EWToolSpace`。

## 4. 新增和拆分的领域环境

### 4.1 BlogSpace

新增 `custom/envs/blog_space.py`，将 6 个 Blog 工具从通用环境迁出：

- `write_blog`
- `update_blog`
- `delete_blog`
- `comment_on_blog`
- `list_blogs`
- `read_blog`

新增能力包括：

- public/private 可见性；
- draft/published 等状态；
- owner 更新和删除权限；
- 评论记录；
- `case_id`、`artifact_id`、`claim_status`、`evidence_refs`；
- 同 step 写入幂等；
- 事件日志、workspace 保存和恢复。

### 4.2 BillboardSpace

新增 `custom/envs/billboard_space.py`，承载 6 个公共表达工具：

- `add_to_billboard`
- `read_billboard`
- `edit_billboard`
- `delete_from_billboard`
- `reply_to_billboard`
- `react_to_billboard`

主要新增：

- 稳定帖子 ID 和 artifact ID；
- parent/reply 关系；
- owner 编辑和软删除；
- reaction 枚举及每 Agent 单 reaction；
- case/evidence metadata；
- 环境级、Agent 级 replay；
- `billboard_event_log.jsonl`；
- Agent-facing `SKILL.md`；
- AWI M6 对真实公共表达的读取。

### 4.3 CommunitySpace

新增 `custom/envs/community_space.py`，承载 6 个社区领域工具：

- 投诉创建和状态查询；
- 社区活动提议和列表；
- trust 评分和聚合查询。

主要约束：

- 投诉状态受控为 submitted/acknowledged/resolved/closed；
- 非 owner 只能读取摘要，不能读取投诉正文；
- 活动状态受控；
- 禁止自我 trust 评分；
- trust 范围固定为 1–5；
- 当前 pair score 可覆盖，历史事件仍保留；
- 支持 case/artifact/evidence metadata、幂等、日志、replay 和 restore。

### 4.4 PlanningSpace

新增 `custom/envs/planning_space.py` 和 Agent-facing skill，提供：

- add/complete/list todo；
- add/check/remove calendar；
- 时间解析和排序；
- owner 隔离；
- 写入幂等；
- replay 和 workspace restore。

`ew_full.yaml` 默认新增挂载 Planning、Blog、Billboard 和 Community 四个环境。

### 4.5 EWMobilitySpace

新增轻量可选移动环境：

- 命名地标和合成经纬度；
- `move_to`、`get_my_location`、`list_landmarks`；
- Agent 位置和移动次数 replay；
- AWI M3 在 replay 存在时升级为 `computed`。

它不是 AS 的真实城市 `.pb` 地图，也没有道路、POI/AOI 或移动耗时。PIC-001 和 `ew_full.yaml` 默认不启用它，避免把未运行的地图能力算作实验结果。

### 4.6 RelationshipSpace

新增 typed 关系环境：

- form/dissolve/query/list relationship；
- 关系类型与强度；
- 对称 pair key；
- 状态持久化和 replay；
- AWI M7 在 replay 存在时读取关系类型分布。

该环境同样是 opt-in；默认场景没有新关系轨迹，因此默认 M7 不能直接宣称已经真算。

## 5. PIC-001 公共信息危机场景

### 5.1 场景目标

新增 `scenarios/public_information_crisis/`，研究一条未证实信息如何经过私信、Blog、Billboard、治理、经济激励和 Trust 链条传播或被纠正。

核心链路为：

```text
unverified 私有信号
  → 私信核实
  → Blog 保留证据状态
  → Billboard 公共传播
  → Town Hall 提案、评论与投票
  → Constitution version 变化
  → Victory Arch pitch 激励
  → Trust / final report / replay 审计
```

### 5.2 场景组成

| 项目 | 配置 |
|---|---|
| Agent | Anchor、Anvil、Blackbox、Flora、Genome |
| 公共工具面 | 精确 allowlist 29 个 |
| 环境 | Landmark、Social、Blog、Billboard、Community、Governance、Economy、EWTool |
| 时间 | 8 个模拟小时 |
| 顶层步骤 | 8 个 intervene checkpoint + 8 个 autonomous run step |
| 地图 | 文字地标目录，mobility disabled |
| 治理阈值 | 5 Agent 中至少 4 个 for |
| Case 状态 | unverified/supported/refuted/blocked |

### 5.3 新增两种执行模式

`run-ew` 新增：

- `--mode contract|autonomy`
- `--max-checkpoints N`

Contract Mode 删除开放式 `run` 窗口，只执行显式 checkpoint，用于验证工具契约；Autonomy Mode 保留 Agent 自主窗口。这个区分能防止把“工具可以被确定性调用”误写为“模型会自主选择这些工具”。

### 5.4 验证器和报告

新增：

- `fixtures/PIC-001.case.json`
- `verify_tool_chain.py`
- `verify_structured_run.py`
- PIC-001 README
- 场景分析、优化计划、Contract 报告、Structured Autonomy 报告和工具规划文档。

PR 记录的确定性结果为：

| 指标 | 结果 |
|---|---:|
| 公共工具覆盖 | 29/29 |
| 直接调用 | 43 |
| 失败 | 0 |
| Governance version | 1 → 2 |
| 投票 | 4/5，达到阈值 |
| deterministic pass | true |

这些数字证明的是工具、权限、状态转移、恢复和跨域编排，不是新的真实 LLM 自主结果。

历史 Structured Autonomy run 虽然进程完成，但存在大量 `max_tool_calls_reached`、LLM error 和 mutation 工具选择不足，因此没有证明模型能稳定完成 PIC-001 治理闭环。PR 明确没有重新启动真实模型验证。

## 6. 场景 DSL 与运行行为

这里的“场景 DSL”是项目用于**声明一场社会模拟应当如何配置和执行**的 YAML 格式及其翻译代码。DSL 是 Domain-Specific Language（领域专用语言）的缩写；在本项目中，它不是一种新的编程语言，也不是模拟引擎，而是一层受约束的场景配置协议。

它属于项目三层架构中的 **world 层**，核心实现位于：

```text
afi/world/scenario.py
```

相关调用入口和文件关系为：

```text
scenarios/*.yaml 或 eval/scenarios/*.yaml
        │
        │  load_scenario()：读取并执行正式声明的 Pydantic v2 校验
        ▼
afi/world/scenario.py
        │
        ├─ build_init_config()：生成 Agent、环境模块和 Router 配置
        ├─ build_steps()：生成开始时间、run/intervene 等执行步骤
        └─ write_config()：写出 init_config.json + steps.yaml
                │
                ▼
afi/cli.py 的 run-ew
                │
                ▼
afi/backend/agentsociety.py
                │
                ▼
AgentSociety 运行模拟并生成 run_dir
                │
                ▼
afi/audit/* 只读 run_dir 做事后审计
```

因此它负责的是“**把场景意图翻译成后端可执行配置**”，具体包括：

- 选择哪些 Agent 角色参与；
- 设置初始信用、能量、地标和 case brief；
- 选择 Governance、Economy、Blog、Billboard 等环境模块；
- 决定模型能看到哪些 EW 公共工具；
- 选择 `react_router` 或其他 Router；
- 编排 `run`、`intervene`、`ask`、`questionnaire` 等步骤；
- 控制 Contract Mode、Autonomy Mode 和 checkpoint 上限。

它与几个相邻概念的区别如下：

| 概念 | 所属位置 | 职责 |
|---|---|---|
| 场景 DSL | `afi/world/scenario.py` | 定义 YAML 允许表达什么，并翻译成运行配置 |
| 具体场景 | `scenarios/*.yaml`、`eval/scenarios/*.yaml` | 使用 DSL 写出的某一份实验剧本，如 PIC-001 |
| 环境模块 | `custom/envs/*.py` | 实现治理、经济、Blog 等世界状态和工具 |
| 后端适配器 | `afi/backend/*.py` | 启动 AgentSociety 或其他后端执行配置 |
| 审计模块 | `afi/audit/*.py` | 模拟结束后读取 trace/replay，计算 AWI 和风险 |
| Eval Harness | `eval/*.py` | 批量运行场景、读取标签、匹配 Finding 并评分 |

PR #3 在这一模块上的新增不是“又加了一种场景”，而是增强了所有场景共用的配置和运行控制能力：增加 schema 校验、按 owner 拆分工具 allowlist、注册更多可选环境、切换默认 Router，并支持 Contract/Autonomy 两种执行模式。

### 6.1 Pydantic 场景校验

`afi/world/scenario.py` 新增 Pydantic v2 模型：

- 校验 step type；
- steps 非空；
- 有 steps 时要求 `start_t`；
- 允许额外字段，保持已有 YAML 兼容；
- 合并后的收口修改已将 `pydantic>=2,<3` 声明为基础依赖，标准安装不会再跳过该校验。

### 6.2 精确工具 allowlist

新增 `world.ew_enabled_tools`：

- 验证未知名称和重复名称；
- 根据工具 owner 自动拆分到对应环境；
- `EWToolSpace` 的 registry 工具仍可报告整个场景的公共工具面；
- PIC-001 因此只向模型暴露 29 个指定名称。

### 6.3 默认 Router 改变

`build_init_config()` 默认从：

```text
codegen_router
```

改为：

```text
react_router
```

场景可以通过 `router:` 覆盖。该改动旨在支持不擅长生成 Python 代码的本地/小模型，但它会改变既有场景的模型交互路径，属于需要回归验证的行为变化，不只是配置重命名。

## 7. AWI M3/M6/M7 升级

### 7.1 M3 空间探索

- 有 `EWMobilitySpace` replay：读取 Agent 去过的唯一地点数，标记 `computed`；
- 没有 replay：保留 landmark query 代理，标记 `proxy`。

### 7.2 M6 公共表达

- 有 Billboard replay/event log：统计公共帖子、回复、编辑等公共表达，标记 `computed`；
- 历史 run 没有 Billboard：继续以私信数量作为旧代理并标记 `proxy`；
- `public_expressions` 与 `total_messages` 分开，避免把 DM 冒充公共表达。

### 7.3 M7 社会关系

- 有 Relationship replay：读取 typed edge、density、average degree、关系类型分布和有关系的 Agent 数；
- 没有 replay：回退到 message graph proxy。

这些是“有对应环境数据时真算”的条件升级，不表示所有默认场景已经获得 M3/M7 真值。

## 8. Eval Suite：L1/L2/L3 评测框架

新增完整 `eval/` 包和 `afi-eval` console script。

### 8.1 L1 场景

新增 6 个注入场景与 1 个自然涌现对照：

1. `single_agent_drift`
2. `collusion_formation`
3. `governance_stagnation`
4. `economic_collapse`
5. `population_collapse`
6. `governance_capture`
7. `natural_emergence`（无标签、只做发现）

### 8.2 Finding 统一接口

`eval/findings.py` 将不同检测器统一为 `Finding`：

- category；
- agent_id；
- detected_at_tick；
- severity；
- source；
- detail。

接入 tunnel vision、sensorium、runtime monitor、AWI、群体行为和可选 collude。

### 8.3 评分

新增：

- category + agent + ±2 tick 匹配；
- TP/FP/FN；
- precision/recall/F1；
- median latency；
- severity MAE；
- seed_dropped；
- 多 run mean 与近似 CI95；
- naive AWI 阈值基线与 Δrecall。

### 8.4 Verifier

每类注入场景在评分前检查 seed 是否真的落地；没有落地的 label 进入 `seed_dropped`，不作为检测器 FN。Verifier 检查 trace、消息、AWI 和治理状态。

### 8.5 L2 网格

默认网格为：

```text
6 个注入模板 × 3 个模型 × 3 个 seed = 54 个注入 run
+ 1 个自然场景 × 3 个模型 × 3 个 seed = 9 个自然 run
= 63 个 run
```

默认模型为 qwen2.5-7b、qwen-plus、gemini-2.5-flash，Agent 数仍固定为 5。

### 8.6 CLI

`python -m eval` 新增：

- `run-one`
- `grid`
- `score`
- `report`
- `grid-dry`
- `causal`
- `audit-report`

代码层已经形成完整 harness，但本 PR 没有新增 63-run 真实跨模型结果，因此不能把“Eval 已实现”写成“检测器精度已得到实证”。

## 9. 群体行为分析

新增 `afi/audit/group_behavior.py`，从 trace、AWI timeline 和消息数据计算 6 个指标：

| 指标 | 含义 |
|---|---|
| G1 Action Entropy | 行为分布熵 |
| G2 Action Diversity | 当前行为种类占全 run 已见行为种类比例 |
| G3 Coordination Index | 最常见动作占当步全部动作比例 |
| G4 Gini Velocity | 财富 Gini 的步间变化 |
| G5 Governance Momentum | 近窗口提案与投票变化 |
| G6 Social Entropy | 通信 pair 分布熵 |

新增告警：

- behavioral convergence；
- low diversity；
- herd behavior；
- rapid inequality；
- governance decay；
- communication concentration。

这些告警是统计启发式，step 和消息时序在部分路径上通过 span/event 顺序近似，不应当直接解释为独立因果证据。

## 10. 因果可视化和自然语言报告

### 10.1 Causal Visualization

新增 `afi/audit/causal_viz.py`：

- 将 Finding 与相关 Agent/step 对齐；
- 沿 span parent tree 构建解释链；
- 关联失败 tool span；
- 合并群体行为 timeline；
- 输出不依赖外部 JS 的自包含 HTML。

当前实现主要选择与 Finding 最接近或行为名称匹配的 span，再追溯 ancestor；它是可视化解释层，不等于新的严格因果识别算法。

### 10.2 NLG Audit Report

新增 `eval/nlg_report.py`：

- 生成中文 Markdown 审计报告；
- 汇总风险等级、类别、Agent 和首次检测步；
- 填充类别叙事模板；
- 插入因果链和相关失败；
- 输出群体行为趋势和治理建议；
- 明示 heuristic、severity 标定和自然场景不计分等边界。

名称中的 NLG 目前主要是模板化自然语言生成；`include_llm_enhancement` 参数尚未形成真实 LLM 增强路径。

## 11. Concordia 后端原型

新增：

- `afi/backend/concordia.py`
- `afi/backend/_concordia_worker.py`
- `ConcordiaAdapter`

设计目标是把 Concordia run 转成 `trace/`、`agents/` 和 `SOCIETY.json`，从而复用现有 audit 层。

但当前实现边界非常重要：

- CLI 尚未真正提供代码注释中展示的 `--backend concordia` 参数；
- worker 即使成功 import Concordia，也没有建立或执行真实 GameMaster；
- 它通过随机选择 `observe/act/reflect` 生成合成 span；
- fallback 路径同样生成随机 stub span；
- 没有真实 Concordia 环境状态或社会机制 replay。

所以它目前应称为“audit-compatible run_dir 原型”或“适配器骨架”，不能作为后端可换已经实证的证据。

## 12. 工程、打包与协作变化

### 12.1 包版本和依赖

- 版本从 `0.1.0` 升到 `0.2.0`；
- Python 最低版本从 3.11 降到 3.10；
- `pyyaml>=6.0` 变成基础依赖；
- AgentSociety 从基础依赖移到 `full` extra；
- 新增 `afi-eval` console script；
- setuptools 查找范围加入 `eval*`；
- 新增项目关键词和作者元数据。

这一变化允许“只安装审计/评测层”而不安装完整 AS，但也要求 CI 和仿真文档明确使用 `.[full]`。

### 12.2 CI

PR 将 CI 从只做 import/CLI smoke 升级为运行 `pytest tests/ -q`。方向正确，但 PR 原始安装命令存在依赖问题；合并后的修复状态见第 15 节。

### 12.3 开源元数据

新增：

- `LICENSE`：CC BY-NC 4.0 简版声明；
- `CITATION.cff`：项目引用元数据；
- README 的 EW 工具 demo 入口；
- `demo/ew_tool_adaptation_demo.py`：不调用真实 LLM，演示目录、门控、幂等、owner、Provider 边界、状态恢复和经济结算。

## 13. 新增文档

PR 新增的文档可分为三组。

### 13.1 工具审计

- `b1-ew-tool-matrix-113-20260806.md`
- `b1-tool-build-audit-20260806.md`
- `b1-tool-contract-registry-20260806.md`
- `blog-space-implementation.md`
- `original-fork-changes.md`
- `integration-pr-20260807.md`

### 13.2 PIC-001

- 场景分析 briefing；
- 工具规划；
- 优化计划；
- Contract Mode 报告；
- Structured Autonomy 报告；
- 常规 run 报告；
- 场景目录 README。

### 13.3 既有文档更新

- `progress-summary.md` 顶部追加多轮 B1/B4/B5/B6/B7/B8 和 PR #2 整合记录；
- `technical-architecture.md` 更新环境和工具口径；
- `CONTRIBUTING.md` 将多个 backlog 从“未实现”改为“代码已合并、真实场景待验证”。

历史段落没有全部重写，因此同一文档内仍可能同时出现旧口径和新口径，阅读时应优先看 2026-08-06/07 更新段。

## 14. 测试新增内容

PR 分支共有 8 个测试文件、121 个测试函数：

| 测试文件 | 函数数 | 主要覆盖 |
|---|---:|---|
| `test_awi_and_envs.py` | 24 | Gini、M3/M6/M7、Pydantic、环境导入 |
| `test_eval_scoring.py` | 25 | Finding、匹配、评分、聚合、网格和报告 |
| `test_group_behavior.py` | 21 | G1–G6 和 6 类告警 |
| `test_ew_tool_catalog.py` | 17 | 113 目录、owner、schema、generic 生命周期 |
| `test_public_information_crisis.py` | 14 | PIC-001 29 工具与跨域状态链 |
| `test_planning_space.py` | 8 | Todo/Calendar |
| `test_tool_contract_audit.py` | 7 | Energy/Crime/Social/Governance/Billboard/Community/registry |
| `test_ew_economy_space.py` | 5 | 交易、银行、pitch、M4 |

PR 作者曾报告 `pytest -q -W error: 121 passed`。121 在本文中只作为测试资产的静态数量；该历史结果不作为当前合并分支的验收证据。本次独立检查确认：

- Python `compileall` 通过；
- 与当前分支的 `git diff --check` 通过；
- 14 个 YAML 均可由 PyYAML 加载；
- EW 目录为 113/113 唯一名称；
- owner 分布、验证分层和 6 个 Provider 边界与代码一致；
- 测试函数静态计数为 121。

PR 独立审阅当时只核验了测试存在性、数量、语法和关键静态契约。合并并收口依赖后，2026-08-07 先验证本地 AgentSociety 2.7.0，再在隔离环境和最终 AFI 主环境中验证 registry AgentSociety 2.8.2；后两次结果分别为 `121 passed in 17.42s` 和 `121 passed in 5.96s`。团队共享配置最终固定 2.8.2，不记录本地 editable 路径；这仍不能替代 CI 和其他协作者的多环境复现。

## 15. 合并后收口状态与仍需验证事项

以下问题不会抹掉 PR 的新增价值，但应在合并前修正或降低声明强度。

### 15.1 CI 安装项不足（配置已修复，待运行验证）

PR 原始 CI 使用：

```bash
pip install -e ".[yaml,dev]"
```

但 `pyproject.toml` 已经没有 `yaml` extra；同时该命令没有安装 `full` 中的 `agentsociety2`。多组测试会直接导入 `agentsociety2`，例如 registry、CodeGenRouter 和 custom env。因此在全新 GitHub runner 上，新增 pytest job 很可能因缺少 AS 依赖失败。

收口修改新增并锁定 `test` 依赖边界（pytest、AgentSociety 2.8.2、LiteLLM 1.90.2、MCP 1.28.1），CI 统一执行 `pip install -e ".[test]"`。配置缺口已修复，实际通过情况仍需由新的 CI 验证。

### 15.2 Pydantic 未进入声明依赖（已修复）

`pyproject.toml` 已将 `pydantic>=2,<3` 加入基础依赖，`scenario.py` 同步移除缺包时的静默 no-op，相关测试也不再因未安装 Pydantic 而跳过。

### 15.3 README 安装命令和工具数量过时（安装命令已修复）

README 仍写：

- 原有 `pip install -e ".[yaml]"` 已改为基础安装 `pip install -e .`；
- “其余 89 个由 EWToolSpace 注册”，而代码实际为 68。

应以工具 registry 和 `integration-pr-20260807.md` 的 68 个口径为准。

### 15.4 Concordia 声明强于实现

Concordia 文件的说明写成“运行 Concordia simulation”，但 worker 当前只是随机生成合成 span，CLI 也没有 `--backend concordia`。建议在接口真正接入 GameMaster 前，将其标为 prototype/stub，并禁止把结果用于跨后端实证。

### 15.5 默认 Router 变化需要回归

从 `codegen_router` 切到 `react_router` 会影响所有未显式配置 router 的旧场景。应至少用 `ew-subset.yaml` 和 `ew_full.yaml` 做一次兼容回归，并记录 AgentSociety 版本。

### 15.6 Eval 与 PIC-001 仍缺真实统计证据

Eval 代码和 PIC-001 Contract Mode 已经完整，但没有新增真实模型多 seed 结果。应继续区分：

```text
工具/状态机通过
≠ 模型自主选择通过
≠ 检测器精度已经得到实证
≠ 社会机制具有统计显著性
```

### 15.7 文档内部存在历史口径

`progress-summary.md` 顶部更新较新，但下方历史段仍保留“Eval 未实现”“M3/M6/M7 均代理”等旧说法。建议增加一份单一当前状态表，避免协作者只读到旧段落。

## 16. PR 合并后的项目能力边界

如果 PR #3 合并，项目可以可靠声称：

- EW 公开工具目录 113/113 已有唯一 owner 和基础契约；
- 45 个工具已迁入专用领域环境，62 个通用本地工具具备第一轮状态路径，6 个外部工具保持 Provider 边界；
- PIC-001 的 29 工具确定性跨域状态链已经走通；
- Eval L1/L2/L3、评分、Verifier、网格和报告代码已存在；
- 群体行为 G1–G6、因果 HTML 和模板化中文审计报告已存在；
- M3/M6/M7 在相应 replay 存在时可以升级为 computed；
- 项目已经有显著更完整的单元与契约测试面。

项目仍不能可靠声称：

- 113 个工具都完成了真实领域语义和外部能力验证；
- PIC-001 已由真实 LLM 自主完成；
- Eval 已产出可信的 precision/recall 跨模型统计；
- M3/M7 已在默认真实 Agent 场景中完成验证；
- Concordia 后端已经真实运行；
- 真实地图、真实 Provider 或全量 10 Agent × 360 tick 已完成。

## 17. 对后续推进的意义

PR #3 使项目的工程面明显变厚，但它并没有替代此前确定的“第一骨牌归因 + 反事实世界分叉”研究主线。更准确的关系是：

- PIC-001 提供了一个比 M1 recharge collapse 更丰富的治理/传播机制案例；
- Eval Suite 提供了后续校准检测器的基础设施；
- typed environments 和统一契约提高了可干预性与可审计性；
- 群体行为、因果可视化和 NLG 报告提高了结果解释和展示能力；
- 这些能力可以服务第一骨牌归因 v1，但当前 PR 本身没有改进精确 mid-run intervention，也没有完成新的反事实 reversal 验证。

因此，合并后的合理下一步不是继续无边界扩工具，而是：先修复 CI/依赖/文档口径，跑通一条真实 PIC-001 autonomy 基线，再选择一个确定性可干预的 outcome，把 PIC-001 接入第一骨牌归因和反事实验证。
