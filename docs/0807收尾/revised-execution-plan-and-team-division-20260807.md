# afi-platform 修订执行计划与团队分工

> 决策日期：2026-08-07
>
> 依据：`overall-design-and-quality-audit-baseline-20260807.md`、`current-project-functional-summary-20260807.md` 及开工代码基线 `c430bb3`
>
> 团队规模：5 人；其中 1 人独立负责可视化，本文件重点安排另外 4 人

> 执行状态：责任人、首批任务、95 项矩阵、缺陷、运行与 schema/API 变更统一维护在 `../management/README.md`，本文件不重复维护动态状态。

## 1. 决策结论

原七步规划的方向基本正确，不需要推翻，但必须进行四项结构性修改：

1. 从“按阶段串行推进”改成“质量门驱动、四条责任线并行”；
2. 在大规模实验前增加正式的全项目质量审计和中等规模 pilot；
3. 归因所需的事件、状态、manifest 和 checkpoint 设计提前，不等大实验结束后才补；
4. 把“复现 EW”收窄为可比较部分的复现，不把压缩场景、不同模型和代理指标写成完整 Season 1 复现。

建议采用的 canonical action 是 `iterate`：沿现有架构继续，但先完成质量收敛和证据协议，再逐级扩大实验规模。

不建议直接执行的替代方案：

- 立即进入大规模长时程实验：框架、指标、run evidence 和 eval 尚未完成逐项审计，重跑风险高；
- 四个人按七个阶段轮流接力：会产生大量等待、上下游返工和模糊 owner；
- 先补所有功能再测试：容易继续增加占位实现，无法判断研究主张是否可信；
- 等所有实验结束后再做归因：届时可能发现缺少必要的 step、状态或 checkpoint 数据。

## 2. 对原七步计划的逐项修改

| 原步骤 | 是否保留 | 修订 |
|---|---|---|
| 1. 合并代码、完善零碎功能、底座收尾 | 保留但扩大 | 改为“建立质量基线、完成 requirements-to-code 审计、修复 P0/P1 工程问题” |
| 2. 多角度运行模拟，检查工具和指标 | 保留并拆分 | 先离线契约和 fixture，再真实 AS smoke，再小规模多模型/多 seed pilot |
| 3. 大规模长时程、复现 EW | 保留但后移 | 只有通过规模准入门后执行；严格区分方向性 M1 对标与完整复现 |
| 4. 构建归因方法 | 提前并行 | event graph 和数据需求从第一阶段开始；正式效果分析使用稳定实验数据 |
| 5. 对归因结果反事实干预 | 保留 | 从 prompt 干预逐步升级到 checkpoint 精确分叉，并验证 intervention landed |
| 6. 思考场景和数据集 | 拆成前后两部分 | 场景 schema/机制模板前置；正式数据集构造在稳定实验和失败分类后进行 |
| 7. 可视化 | 独立并行 | 可视化人员独立推进，但首阶段必须共同确定数据 API 和 schema |

## 3. 为什么必须增加“质量审计”和“中等规模 Pilot”

当前代码已经有较多功能和 121 个测试资产，但仍存在三类风险：

### 3.1 工程风险

- README、CI 和 `pyproject.toml` 的依赖口径曾不一致，已于 2026-08-07 收口；
- Pydantic v2 已正式声明为基础依赖，场景校验不再静默降级；
- 121 是现有测试资产数量；本机已在隔离环境和 AFI 主 `.venv` 中使用团队锁定的 AgentSociety 2.8.2 重新通过全量测试，CI 和其他协作者仍需复现；
- 主路径只有 AgentSociety，Concordia 仍是接口原型。

### 3.2 功能质量风险

- 113 个工具中有 62 个 generic local 和 6 个 provider boundary；
- 文件、函数、注册和固定返回可能被误写成完整能力；
- M3/M6/M7 存在 computed/proxy 双路径；
- 部分环境的 canonical owner、跨域 ID 和恢复一致性仍需逐项查验。

### 3.3 研究证据风险

- 评测 harness 存在，不代表网格已经真实跑完；
- 单次 contract 或 deterministic run 不等于自主 Agent 行为稳定；
- 不同模型、场景规模和时间压缩使 EW 对标只能部分成立；
- 如果先跑大规模实验，再发现 detector 或 replay 语义错误，已有数据可能全部失效。

因此必须采用：

```text
离线质量审计
→ 真实后端小规模 smoke
→ 中等规模 pilot
→ 规模准入评审
→ 大规模长时程
```

## 4. 修订后的总体执行路线

### Phase 0：项目基线冻结与责任边界

目标：让五个人针对同一设计、同一 commit 和同一证据口径工作。

交付物：

- 总体设计基线；
- 当前功能总结；
- 95 项 requirement audit matrix；
- 模块 owner 和 reviewer；
- `run_dir` 证据协议草案；
- 分支、PR、变更和测试规则。

退出条件：

- 所有 P0/P1 审计项有 owner；
- 共享文件和接口 owner 唯一；
- 不再使用 AWI 11、完整 Season 1 已复现、113 工具全部成熟等旧口径。

### Phase 1：底座质量收敛

目标：把当前“大量功能已存在”的代码收敛为可安装、可测试、可追踪的 release candidate。

并行工作：

- 工程与运行：安装、CI、CLI、preflight、manifest、状态协议；
- 工具与环境：owner、权限、幂等、restore、replay、PIC 核心工具；
- 审计与指标：AWI 公式和数据源、detector fixture、step 对齐；
- 评测与实验：Label/Verifier/scoring 独立性、离线 scorecard fixture。

退出条件 Gate-F1：

- fresh clone 安装流程通过；
- 全量离线测试通过且没有宽泛 skip；
- 14 份 YAML 校验通过；
- PIC-001 Contract 核心链通过；
- AWI M1–M9 fixture 有手算对照；
- Eval fixture 能产生可解释分数；
- run manifest 和 process/step/scenario 状态最小版本可用。

### Phase 2：真实后端小规模集成

目标：验证离线契约在真实 AgentSociety registry、router 和 run_dir 中成立。

建议实验集：

1. `ew-economic-smoke`；
2. `ew-planning-smoke`；
3. PIC-001 contract smoke；
4. 一个 5 Agent × 3–5 step autonomy smoke；
5. 一个包含 Energy/Crime 的短场景。

重点不是研究结果，而是检查：

- tool schema 是否被 Agent 正确看到；
- mutation 是否真实发生；
- retry 是否重复写入；
- trace、replay、env state 是否一致；
- dead Agent、失败工具和部分运行能否被审计；
- 报告是否忠实反映运行状态。

退出条件 Gate-F2：

- 核心 mutation 工具达到 L3/E3；
- run_dir 数据完整性检查通过；
- PIC-001 Contract 的 expected call、state 和 artifact 可对齐；
- 至少一条 autonomous run 有完整、非人工补写的证据链。

### Phase 3：中等规模 Pilot 与鲁棒性检查

目标：在付出大规模成本前，发现模型、种子、场景、指标和后端的系统性问题。

建议第一轮规模：

- 3 个代表场景：single-agent drift、population collapse、PIC-001 autonomy；
- 2 个可比较模型；
- 每模型 3 个 seed；
- 5 Agent；
- 10–15 step；
- 总量约 18 个运行。

建议第二轮按第一轮失败集中扩展，而不是自动跑满所有组合。

检查内容：

- run 成功率、平均耗时和成本；
- seed landed rate；
- 工具调用成功率和 schema failure；
- detector precision/recall/latency；
- AWI 跨 seed 方差；
- retry、timeout 和部分 run 比例；
- 报告与人工抽查一致性；
- event graph 能否覆盖后续归因所需节点。

退出条件 Gate-Pilot：

- 运行失败率和 dropped seed rate 可接受且原因明确；
- 至少两类 detector 有可解释的 TP/FP/FN；
- 关键指标在人工抽查中无公式或时序错误；
- 单 run 成本和时间可外推；
- 大规模实验问题、预算和停止条件已冻结。

### Phase 4：大规模长时程实验

目标：获取能够支撑社会风险分析、跨模型比较和后续归因的数据。

规模不应预先写死。由 Pilot 决定：

- 场景集合；
- 模型集合；
- seed 数；
- 5 或更多 Agent；
- 15、60 或更长 step；
- 是否启用真实移动、外部 provider 或高成本 judge。

研究输出应分成三类：

1. 可严格复核的本平台内部跨模型/跨 seed 比较；
2. 与 EW M1 的方向性、受限对标；
3. 无法直接与 EW 对齐的新增指标和发现。

“复现 EW”完成标准必须在实验前写清：

- 同模型、同 Agent 数、同时间粒度、同世界机制才可称匹配复现；
- 模型或机制不同但结局 bucket 相似，只能称方向性对照；
- M2–M9 若无 EW per-world ground truth，不能称数值复现。

退出条件 Gate-Scale：

- 原始 run、manifest 和环境可复现；
- 至少完成预先声明的模型 × seed 组合；
- 失败和排除进入分母；
- 主要结论经过人工抽查和统计汇总；
- 数据满足归因所需字段。

### Phase 5：归因方法与结果分析

该阶段的方法准备从 Phase 1 就开始，但正式结论使用 Phase 4 的稳定数据。

方法路线：

1. event graph 完整性；
2. M1 collapse localizer 校准；
3. 增加 M8 hoarding、M9 capture、governance stagnation；
4. 比较 earliest-event、rule-based path 和其他轻量基线；
5. 人工标注一小批 first-domino case；
6. 评估 top-k 命中和证据充分性。

退出条件 Gate-Attr：

- localizer 不只在一个写死 fixture 上工作；
- unknown/insufficient evidence 可以正常返回；
- 至少两个 outcome 类型通过人工核对；
- 关联链和因果结论在报告中明确区分。

### Phase 6：反事实干预

建议分三层推进：

- CF-v0：开局 prompt 强化干预，用于验证方向；
- CF-v1：将运行拆分，在指定 step 插入 intervention；
- CF-v2：从同一 checkpoint 分叉，多 seed 比较结果分布。

每次反事实必须检查：

- intervention 是否实际执行；
- 除目标干预外，其他初始条件是否一致；
- 结局是避免、延迟还是没有变化；
- 单次差异是否在多 seed 中稳定；
- 是否存在模型随机性导致的假归因。

退出条件 Gate-CF：

- 至少一种风险的精确 step 分叉成立；
- intervention landed 有直接证据；
- baseline/CF 有共同前缀或清楚说明无法保证；
- 不用 n=1 结果宣称普遍因果。

### Phase 7：场景体系与数据集

场景工作分两部分：

### 前置部分，从 Phase 1 开始

- 完善 DSL 和 checkpoint schema；
- 定义场景机制、变体、label 和 verifier；
- 保证工具面和数据面满足实验需要。

### 研究性部分，在 Phase 4–6 后开始

- 根据真实失败模式构造新场景；
- 区分机制多样性和故事表面多样性；
- 形成 train/dev/test 或 calibration/held-out 划分；
- 保存原始 run、Finding、人工复核和归因标注；
- 建立数据版本、License、schema 和 provenance。

最终场景/数据集不应只包含提示词注入成功的正样本，还应包含：

- clean run；
- seed did not fire；
- detector false positive；
- partial/corrupt run；
- 不同严重度和不同形成机制；
- 自然涌现并经人工复核的风险。

### Phase 8：可视化并行线

可视化人员独立推进，但必须在 Phase 0–1 与四条后端责任线确定接口：

- `RUN_MANIFEST` schema；
- AWI snapshot/timeline schema；
- Finding 和 Alert schema；
- event graph schema；
- map/mobility schema；
- Eval scorecard schema；
- process/step/scenario 状态。

两类产品建议保持分离：

1. L3 整体操作界面：场景配置、运行、监控、报告和结果比较；
2. 底层可解释界面：执行轨迹、tool call、状态变化、因果链和地图。

可视化层不得重新定义指标或读取未经审计的隐式字段。

## 5. 四位非可视化成员的分工原则

不建议“一人负责一个阶段”。阶段会串行阻塞，而且 Phase 4 之后所有人都会争抢实验和分析工作。

建议按长期稳定的系统责任线分工：

```text
成员 A：平台运行与系统集成
成员 B：环境与工具语义
成员 C：审计、指标与归因
成员 D：场景、评测与实验
```

四条线围绕同一个 `run_dir` 证据契约协作。

## 6. 成员 A：平台运行与系统集成

### 核心职责

- 项目架构守门；
- Python 打包、依赖、README 安装和 CI；
- AgentSociety adapter、preflight、CLI 和运行生命周期；
- 场景 compiler 的系统部分；
- `RUN_MANIFEST`、process/step/scenario 状态；
- 多模型运行隔离、resume/rerun/失败处理；
- 主分支集成和 release gate。

### 主要代码所有权

- `afi/backend/`
- `afi/cli.py`
- `afi/world/scenario.py`
- `pyproject.toml`
- `.github/workflows/`
- 运行 manifest/status 新模块

### 第一阶段任务

1. `[已完成]` 修复 `[yaml]`、Pydantic、README 和 CI 不一致；
2. 建立可重复的项目环境并执行全量测试；
3. 设计并实现最小 run manifest；
4. 增加后端/model/router/tool mutation preflight；
5. 明确 rerun、resume 和 overwrite；
6. 真实 AS smoke 的统一执行脚本和结果索引。

### 交付指标

- fresh clone 成功；
- CI 离线 job 稳定；
- AS integration job 可选择运行；
- 每个 run 有可追溯 manifest；
- 失败能定位到明确阶段。

## 7. 成员 B：环境与工具语义

### 核心职责

- 13 个环境的领域状态和不变量；
- 113 项工具目录、owner、schema 和成熟度；
- 权限、幂等、并发、持久化和 restore；
- canonical ownership 和跨域 ID resolver；
- PIC-001 Contract 工具链；
- 外部 provider interface。

### 主要代码所有权

- `custom/envs/`
- `afi/world/ew_tools.py`
- environment-facing `SKILL.md`
- PIC deterministic tool-chain validator

### 第一阶段任务

1. 将 113 项工具按 L0–L5 重新评级；
2. 优先审计 PIC-001 的 29 项和核心 mutation 工具；
3. 检查 duplicate state、模糊 ID、固定成功和通用 handler 占位；
4. 对转账、投票、帖子、proposal、pitch 做 retry/restore 测试；
5. 统一 canonical artifact refs；
6. 明确 6 个 provider 工具的真实接口和离线行为。

### 交付指标

- 核心工具达到 L3/E3；
- 同一对象只有一个 owner；
- restore 后状态一致；
- retry 不产生重复 mutation；
- PIC contract 状态断言可复核。

## 8. 成员 C：审计、指标与归因

### 核心职责

- run data loader 和完整性检查；
- AWI M1–M9；
- sensorium、tunnel vision、runtime monitor；
- 群体行为 G1–G6；
- causal/event graph、第一骨牌和反事实方法；
- 通用审计 HTML 和因果报告；
- 指标和 detector 的 fixture、阈值及人工核对。

### 主要代码所有权

- `afi/audit/`
- `afi/world/counterfactual.py`，但运行部分由成员 A review
- 通用 audit report

### 第一阶段任务

1. 为 AWI 九族建立手算 fixture；
2. 检查 computed/proxy/stub/degenerate 回退；
3. 审计 step 对齐和 parent chain；
4. 为 G1–G6 建边界和短 run 测试；
5. 定义 event graph v1 schema，提前列出大实验必须记录的数据；
6. 复核 M1 localizer，设计 M8/M9 扩展接口。

### 交付指标

- 指标公式和实际 replay 一致；
- 缺数据不会产生误导值；
- detector 输出带证据引用；
- event graph 可覆盖 behavior/state/institution/artifact；
- 归因能返回 unknown。

## 9. 成员 D：场景、评测与实验

### 核心职责

- 场景研究设计和机制多样性；
- Eval 的 Label、Finding adapter、Verifier、scoring、grid 和 scorecard；
- 实验 protocol、模型/seed/规模选择和预算；
- smoke、pilot 和 scale campaign 执行；
- 运行数据质量、结果索引和人工抽查；
- 后续数据集 schema、划分和 provenance。

### 主要代码所有权

- `eval/`
- `eval/scenarios/`
- `scenarios/*.yaml`
- PIC autonomy/replay verifier
- 实验报告与数据索引

### 第一阶段任务

1. 检查 Label 与 detector 是否独立；
2. 逐场景验证 seed landed 条件；
3. 手算评分 fixture，覆盖空标签、重复 Finding、时间窗和 dropped seed；
4. 设计 18-run Pilot protocol；
5. 建立 run inclusion/exclusion 和人工抽查规则；
6. 输出实验预算、停止条件和规模外推。

### 交付指标

- scorecard 分母完整；
- dropped/failed/skip 可追溯；
- Pilot 可复现；
- 场景是机制多样，而非只换故事；
- 大规模实验有预注册协议。

## 10. 文件边界与交叉评审

### 10.1 单一 owner

| 共享区域 | Primary owner | 必须 review |
|---|---|---|
| `scenario.py` | A | B、D |
| `ew_tools.py` | B | A、C |
| `counterfactual.py` | C | A、D |
| `afi/audit/html_report.py` | C | 可视化人员 |
| `eval/report.py` | D | C、可视化人员 |
| `pyproject/CI` | A | 至少一名其他成员 |
| PIC YAML | D | B、C |
| PIC Contract validator | B | D |
| PIC Replay/Autonomy verifier | D | B、C |

### 10.2 推荐 reviewer 配对

- A 的 PR：D 主审，检查可运行和实验可复现；
- B 的 PR：C 主审，检查状态是否可审计；
- C 的 PR：B 主审，检查指标是否对应真实领域状态；
- D 的 PR：A 主审，检查运行 protocol 和依赖是否可执行；
- 可视化 PR：对应数据 owner 审核，不允许 UI 自己修正后端语义。

## 11. 四人协作的固定接口

四人不是靠口头同步，而应冻结以下机器可读接口：

| 接口 | 生产者 | 消费者 |
|---|---|---|
| Scenario schema | A、D | B、A runtime |
| Tool contract/catalog | B | A router、C audit、D scenario |
| Domain replay/event schema | B | C、D、可视化 |
| Run manifest/status | A | C、D、可视化 |
| AWI/Finding/Alert schema | C | D、可视化 |
| Eval result/scorecard schema | D | C、可视化 |
| Event graph schema | C | D、可视化 |

任何 schema 修改应包含：

- version；
- migration/backward compatibility；
- producer test；
- consumer test；
- 示例 fixture；
- changelog。

## 12. 建议的前三个 Sprint

### Sprint 1：审计和修复基线

- A：安装/CI/manifest/preflight；
- B：PIC 29 工具和 canonical owner 审计；
- C：AWI fixture、step 对齐、event graph schema；
- D：Eval fixture、Verifier 独立性、Pilot protocol；
- 可视化：只读取 fixture，搭建数据适配层。

共同里程碑：Gate-F1。

### Sprint 2：真实后端集成

- A：统一 AS smoke runner；
- B：修复真实 router/tool/state 问题；
- C：对真实 run 做完整性和指标核对；
- D：运行并验收短场景；
- 可视化：接入真实 run manifest 和 timeline。

共同里程碑：Gate-F2。

### Sprint 3：18-run Pilot

- A：运行稳定性、重试和资源监控；
- B：工具失败和状态一致性分析；
- C：detector、AWI 和 event graph 分析；
- D：组织实验、scorecard 和人工抽查；
- 可视化：Pilot dashboard、轨迹和地图原型。

共同里程碑：Gate-Pilot 和是否进入大规模实验的正式决策。

## 13. 管理机制

### 13.1 每周共同维护四张表

1. Requirement audit matrix；
2. P0–P3 defect board；
3. Run registry；
4. Schema/API change log。

### 13.2 PR 完成条件

每个 PR 必须说明：

- 对应 requirement ID；
- 修改的 canonical owner；
- 测试等级；
- 是否有真实后端证据；
- schema 是否变化；
- 当前成熟度从 L 几提升到 L 几；
- 仍不能支持什么主张。

### 13.3 阶段决策

只有通过对应 Gate 才进入下一规模。Gate 未通过时优先修复，不以“已经排期”作为继续扩容理由。

## 14. 最终建议

原规划应保留为高层研究逻辑：

```text
底座 → 实验 → 长时程 → 归因 → 反事实 → 场景/数据集 → 可视化
```

但实际执行必须改为：

```text
质量基线
→ 离线契约审计
→ 真实后端 smoke
→ 中规模 Pilot
→ 规模准入
→ 大规模长时程
→ 归因验证
→ 精确反事实
→ 场景/数据集沉淀

同时四条责任线持续并行：
运行集成 │ 工具环境 │ 审计归因 │ 场景评测
```

这套调整的主要价值是：在投入大规模模型成本之前，先证明平台记录的数据、工具状态、指标、检测器和评分可信；同时让四位成员拥有稳定的模块边界和持续工作面，不需要等待前一个阶段全部结束。
