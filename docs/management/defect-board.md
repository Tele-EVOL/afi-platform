# P0–P3 缺陷与任务板

优先级：P0 数据/结论错误或安全阻断；P1 阻断 Gate 或核心语义；P2 重要工程质量；P3 优化。`Resolved` 必须有证据，不能只写“已处理”。

| ID | P | 问题 | Owner | Reviewer | 状态 | 关闭证据/下一步 |
|---|---:|---|---|---|---|---|
| ENV-001 | P2 | CI/README 曾引用不存在的 `yaml` extra | A | C | Resolved | `1268357`；统一为 `test/full` |
| ENV-002 | P1 | Pydantic 曾实际 import 但未正式声明 | A | D | Resolved | `1268357`；基础依赖 `pydantic>=2,<3` |
| ENV-003 | P1 | AgentSociety 本地源码与共享版本漂移 | A | C | Resolved | `c430bb3`；共享锁定 2.8.2，legacy 2.7.0 被忽略 |
| TEST-001 | P2 | “121 tests”缺少本机复核 | A | C | Resolved local | AS 2.8.2 隔离环境与主 `.venv` 均 `121 passed`；远端另见 CI-001 |
| TEST-002 | P2 | Community fixture 的 replay 路径越出临时目录，依赖宿主写权限 | B | A | Resolved | fixture 使用真实嵌套 workspace，并断言 replay 留在临时目录；本次全量回归 |
| RUN-001 | P1 | 标准 run manifest 尚未实现 | A | C | Open | A-F1-01；覆盖 D-06/R-07/W-10 |
| RUN-002 | P1 | process/step/scenario 状态未正式分层 | A | C | Open | A-F1-01；禁止 completed 推导 passed |
| RUN-003 | P1 | rerun/resume/overwrite 契约和保护不足 | A | C | Open | A-F1-01；补冲突目录、恢复和覆写测试 |
| RUN-004 | P1 | 真实 AgentSociety preflight/smoke 无标准证据索引 | A | D | Open | A-F1-02；只读和 mutation smoke 分开 |
| AUD-001 | P1 | AWI M1–M9 缺完整手算 fixture 与数据源审计 | C | A+D | Open | C-F1-01；逐项保存公式、时基、质量标签 |
| AUD-002 | P1 | detector 的 step/round 对齐与 false-positive 边界未系统复核 | C | D | Open | C-F1-01；加入跨 span parent chain fixture |
| TOOL-001 | P1 | 113 工具注册完成不等于语义成熟 | B | A+C | Open | B-F1-01；按 L0–L5 盘点，优先 mutation/provider |
| TOOL-002 | P1 | canonical owner、跨域 ID、retry/restore 需负例验证 | B | A+C | Open | B-F1-01；PIC 核心链先做 |
| EVAL-001 | P1 | Label/Verifier/Detector 独立性尚未形成审计证据 | D | C | Open | D-F1-01；verifier 不调用被测 detector |
| EVAL-002 | P1 | 固定 regression score fixture 和分母规则不完整 | D | C | Open | D-F1-01；seed、failed、skipped 全记录 |
| YAML-001 | P1 | 14 份 YAML 未在统一命令下批量校验 | D | A | Open | D-F1-01；加载、compile、未知模块/工具负例 |
| CI-001 | P2 | 当前共同基线尚未在远端 CI 运行 | A | C | Blocked external | GitHub 凭据失效且远端目标待确认；恢复后推分支触发 CI |
| GIT-001 | P2 | `origin` 是个人仓库，团队仓库目标为 Tele-EVOL | A | D | Blocked external | 推送前确认 origin/upstream 策略，不盲目改写远端 |
| Q-001 | P2 | fresh clone 安装尚未在干净目录验证 | A | C | Open | A-F1-02；按 README 从零安装并保存版本/命令结果 |
| DOC-001 | P2 | CONTRIBUTING/协作指南仍有 115 tests、可选 Pydantic、`yaml` extra 旧口径 | A | C | Resolved | 开工基线同步修改；待本次 commit 定位 |
| MGMT-001 | P1 | 95 项 requirement 无逐项 owner/状态表 | A | C | Resolved | `requirement-audit-matrix.md` 恰好登记 95 项；待本次 commit 定位 |

## 新增与关闭规则

- P0/P1 必须在发现当天填 owner 和 reviewer；无 owner 不允许进入开发。
- 关闭项需链接 commit、测试名、run ID 或证据文件；只有口头结论时保持 Open。
- 外部阻断写 `Blocked external`，同时写清解除条件；不把阻断项伪装为 Resolved。
