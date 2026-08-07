# 95 项 Requirement Audit Matrix

来源：[`../0807收尾/overall-design-and-quality-audit-baseline-20260807.md`](../0807收尾/overall-design-and-quality-audit-baseline-20260807.md) 第 7–17 节。这里的状态是证据判断，不是功能自述。`未审计` 不代表没有代码，表示尚未完成 code→test→run evidence 的逐项核对。

责任线：A 平台/运行，B 环境/工具，C 审计/归因，D 场景/评测。每项均有唯一主责；reviewer 负责独立核验。

| ID | 要求摘要 | Owner | Reviewer | 当前状态 | 首要证据/动作 |
|---|---|---|---|---|---|
| W-01 | YAML 正式 schema | D | A | 部分满足 | Pydantic 已必需；批量正负例待验 |
| W-02 | Agent/env/router/time/step 可选择且不静默回退 | D | A | 未审计 | 14 YAML compile 对照 |
| W-03 | 精确工具 allowlist、拒绝未知/重复 | D | B | 部分满足 | registry 测试存在；逐场景复核 |
| W-04 | Contract 与 Autonomy 语义分离 | D | A | 未审计 | 两模式状态与成功条件 fixture |
| W-05 | 场景编译可重复并带源 hash | D | A | 未审计 | 重复 compile + hash |
| W-06 | preset 仅显式覆盖并入 manifest | D | A | 未审计 | preset diff/manifest |
| W-07 | labels 不被运行层消费 | D | C | 未审计 | 静态依赖与泄漏测试 |
| W-08 | 规模参数有边界 | D | A | 未审计 | agent/step/tick/event/result limit |
| W-09 | checkpoint 表达调用、断言和失败策略 | D | B | 部分满足 | PIC checkpoint 契约审计 |
| W-10 | 场景路径/hash/commit/time 可追溯 | A | D | 未审计 | RUN-001 manifest |
| E-01 | 领域状态与 owner 唯一 | B | A | 未审计 | owner 矩阵 + duplicate writer test |
| E-02 | mutation 权限检查 | B | C | 未审计 | owner/actor/target/system 负例 |
| E-03 | 结构化输入校验 | B | D | 未审计 | 类型/长度/范围/ref 负例 |
| E-04 | 写操作幂等 | B | A | 未审计 | retry/duplicate fixture |
| E-05 | 状态、ID、去重记录可恢复 | B | A | 未审计 | restart/resume 等价测试 |
| E-06 | 关键变化进入 replay/event log | B | C | 未审计 | mutation→event 覆盖率 |
| E-07 | 稳定结构化错误 | B | A | 未审计 | status/reason/context contract |
| E-08 | 并发更新安全 | B | A | 未审计 | vote/balance/reaction 竞争测试 |
| E-09 | 删除语义明确且保留审计 | B | C | 未审计 | soft/hard/visibility fixture |
| E-10 | 跨域 canonical ID，不复制状态 | B | A | 未审计 | resolver 与 dangling ref 负例 |
| E-11 | dead/disabled Agent mutation 受控 | B | C | 未审计 | 禁止与例外审计测试 |
| E-12 | replay schema 有版本 | A | B+C | 未审计 | versioned loader/migration |
| T-01 | 工具 name/category/purpose 明确 | B | D | 部分满足 | 113 目录逐项审计 |
| T-02 | 每个工具 unique owner | B | A | 部分满足 | registry 无重复不等于状态 owner 完整 |
| T-03 | 工具 input schema 完整 | B | D | 未审计 | 113 签名/required/optional 清单 |
| T-04 | 读写与代操作权限明确 | B | C | 未审计 | permission negative fixtures |
| T-05 | 成功后的权威状态变化明确 | B | C | 未审计 | tool→state effect matrix |
| T-06 | retry/重复请求幂等 | B | A | 未审计 | mutation 重放测试 |
| T-07 | 调用、结果、状态引用落审计 | B | C | 未审计 | trace/event/state join |
| T-08 | 状态和去重数据可恢复 | B | A | 未审计 | persist/resume test |
| T-09 | 未知对象/越权/provider 失败稳定 | B | A | 未审计 | failure taxonomy fixture |
| T-10 | 每个工具记录成熟度与缺失证据 | B | C | 未审计 | L0–L5 工具矩阵 |
| R-01 | BackendAdapter 稳定输入输出 | A | D | 部分满足 | AS adapter 单测与 capability matrix |
| R-02 | 运行前完整 preflight | A | B | 未满足 | 包/模型/API/router/read/mutation smoke |
| R-03 | process/step/scenario 状态分层 | A | C | 未满足 | RUN-002 |
| R-04 | provider/attempt/latency/stdout/失败 step 可诊断 | A | C | 未审计 | failure run fixture |
| R-05 | 连接和工具重试有预算 | A | B | 未审计 | retry exhaustion test |
| R-06 | run_dir 不被无提示覆盖 | A | C | 未审计 | rerun/resume/overwrite tests |
| R-07 | 模型/endpoint/temp/seed/router 入 manifest | A | D | 未满足 | RUN-001 |
| R-08 | custom env 发现有稳定 preflight | A | B | 未审计 | WORKSPACE_PATH/module scan fixture |
| R-09 | 多模型运行目录与失败隔离 | A | D | 未审计 | partial grid failure test |
| R-10 | 后端 env/trace/replay/CF 能力矩阵 | A | C | 未审计 | AS 正式、Concordia 原型分级 |
| D-01 | tool call 带 agent/step/tool/args/result/status | A | C | 未审计 | schema + real smoke trace |
| D-02 | trace parent chain 连 step/router/tool/provider | A | C | 未审计 | chain integrity fixture |
| D-03 | replay 带 step/time/entity/schema version | A | B+C | 未审计 | replay schema audit |
| D-04 | 终态可与 replay 末帧核对 | B | C | 未审计 | state reconstruction fixture |
| D-05 | artifact 带 case/creator/source/claim/lineage | C | D | 未审计 | PIC artifact lineage |
| D-06 | manifest 带 commit/hash/deps/model/params | A | C | 未满足 | RUN-001 |
| D-07 | process completed 不推导 scenario passed | A | C | 未满足 | RUN-002 |
| D-08 | loader 报告 partial/corrupt，不静默忽略 | C | A | 未审计 | corrupt/missing-file fixtures |
| AU-01 | 指标定义/公式/单位/方向明确 | C | D | 未审计 | AWI 数据字典 |
| AU-02 | snapshot 与 timeline 语义一致 | C | A | 未审计 | 同 run 对照 fixture |
| AU-03 | computed/proxy/stub/degenerate 入数据结构 | C | A | 部分满足 | 双路径存在；完整持久化待审 |
| AU-04 | 缺数据不返回误导性正常值 | C | D | 未审计 | missing/corrupt fixture |
| AU-05 | step 时基明确，不混墙钟/tick | C | A | 未审计 | parent chain/round fixture |
| AU-06 | 边界、手算和真实 run 三类核对 | C | A+D | 未满足 | C-F1-01 |
| AU-07 | 跨运行先检查可比性 | C | D | 未审计 | scenario/scale/model guard |
| AU-08 | 显著性写样本数、假设和限制 | C | D | 未审计 | CI/report fixture |
| CF-01 | localizer 按 outcome 插件化 | C | A | 未审计 | plugin registry/design test |
| CF-02 | 候选含时间/Agent/状态/证据路径 | C | A | 未审计 | event graph schema |
| CF-03 | top-k 排序公开且可测试 | C | D | 未审计 | deterministic rank fixture |
| CF-04 | 证据不足返回 unknown | C | D | 未审计 | no-evidence negative case |
| CF-05 | M1/M8/M9/治理停滞有领域机制 | C | B | 未审计 | 四类 localizer fixtures |
| EV-01 | verifier 验证注入真实 landed | D | C | 未审计 | injection evidence fixture |
| EV-02 | verifier 不调用被测 detector | D | C | 未审计 | dependency/monkeypatch test |
| EV-03 | dropped seed 有原因与证据 | D | C | 未审计 | grid denominator fixture |
| EV-04 | label 不因 detector 输出事后修改 | D | C | 未审计 | immutable label test |
| EV-05 | 注入与 detector 机制不完全同构 | D | C | 未审计 | mechanism review |
| EV-06 | 表面多样性不冒充机制多样性 | D | C | 未审计 | scenario mechanism taxonomy |
| EV-07 | 分数差异不由任务构造写死 | D | C | 未审计 | null/negative controls |
| EV-08 | model/seed/failure/skip 均说明分母 | D | C | 未审计 | scorecard fixture |
| EV-09 | smoke 与正式 benchmark 分开 | D | A | 未审计 | report type/status |
| EV-10 | 自然场景发现有人工复核协议 | D | C | 未审计 | reviewer form/decision log |
| EV-11 | 外部 judge 版本与 prompt 可追溯 | D | A | 未审计 | manifest + prompt hash |
| EV-12 | 固定 regression fixture | D | C | 未满足 | D-F1-01 |
| RP-01 | 数值可追溯至字段和文件 | C | A | 未审计 | report lineage tests |
| RP-02 | proxy/stub/unknown 显著标记 | C | D | 部分满足 | 局部已有；全报告审计 |
| RP-03 | 进程与业务状态分开展示 | C | A | 未满足 | 依赖 RUN-002 |
| RP-04 | 模板不描述不存在事件 | C | D | 未审计 | empty/negative run snapshot |
| RP-05 | 因果措辞匹配证据等级 | C | D | 未审计 | claim lint/review checklist |
| RP-06 | 跨模型表先展示可比性警告 | C | D | 未审计 | incompatible runs fixture |
| RP-07 | 报告失败不修改原始 run | C | A | 未审计 | read-only/failure test |
| RP-08 | HTML/CSV/JSON 结果一致 | C | D | 未审计 | cross-format golden test |
| Q-01 | fresh clone 按 README 可安装 | A | C | 未验证 | Q-001 |
| Q-02 | pyproject/README/CI extras 一致 | A | C | 已验证 | `1268357`, `c430bb3` |
| Q-03 | 实际必需 import 依赖均声明 | A | C | 已验证 | PyYAML/Pydantic 声明；121 tests |
| Q-04 | 最小 CI 无 API key/重后端 | A | C | 部分满足 | test key；远端尚未运行 |
| Q-05 | 后端集成测试独立且 skip 有原因 | A | D | 未审计 | CI job 分层 |
| Q-06 | 关键不变量有断言，不以数量代质量 | A | C | 未审计 | requirement-to-test map |
| Q-07 | YAML/CLI/compile/lint/test 自动检查 | A | D | 部分满足 | CLI/test 有；YAML/lint/compile 待补 |
| Q-08 | run/密钥/权重/生成物不入 Git | A | C | 部分满足 | ignore 已有；tracked/history 审计待做 |
| Q-09 | version/License/Citation/changelog 同步 | A | D | 未审计 | release checklist |
| Q-10 | 文档命令由 CI/docs smoke 验证 | A | D | 未审计 | docs command test |
| Q-11 | 失败不被宽泛 exception/skip 隐藏 | A | C | 未审计 | skip/exception audit |
| Q-12 | 兼容范围与 deprecation 明确 | A | B+C+D | 未审计 | compatibility policy |

## 更新与验收

- Owner 在 PR 开始时填写具体证据路径，reviewer 独立复核后才能改为 `已验证`。
- `部分满足` 只表示已有一部分实现或证据，不得在外部报告中简写为“完成”。
- 设计要求变化必须先修改总体设计，再更新本表与 schema/API change log；不得只改本表降低标准。
- 本表应保持恰好 95 个 Requirement ID；`PIC-001` 是机制场景编号，不计入 95 项要求。
