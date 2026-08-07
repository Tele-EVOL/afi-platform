# 开工基线与首批任务

> 基线日期：2026-08-07  
> 本地基线 commit：`c430bb3`  
> 工作分支：`codex/b1-ew-complete_jw`

## 1. 开工结论

依赖、AgentSociety 版本、Pydantic、YAML 安装口径和本地全量测试环境已经收口，可以开始 Phase 0/1。当前尚未证明 fresh clone、远端 CI、真实 AgentSociety smoke、run manifest/status、AWI 手算 fixture 和 Eval 独立性，因此不得直接开始中大规模实验。

远端管理仍有两项外部事项：本地 `origin` 指向 `zhangjun221/afi-platform`，团队目标仓库为 `Tele-EVOL/afi-platform`；2026-08-07 检查时本机 GitHub CLI 凭据无效。完成身份与目标确认前，不推送本分支。

## 2. 正式责任分配

以下分配自 2026-08-07 起作为项目正式责任映射。A–D 表示稳定责任线，后续任务、缺陷、Requirement 和 PR 均优先使用责任线编号，并同时标明实际负责人。

| 责任线 | Owner | 核心范围 | Reviewer 规则 |
|---|---|---|---|
| A 平台、运行与系统集成 | yilu | 安装/CI/CLI、backend、run_dir、manifest、状态、preflight | C；涉及场景时 D |
| B 环境与工具语义 | jiaqi | 113 工具、canonical owner、权限、幂等、持久化、provider | A；指标接口由 C |
| C 审计、指标、归因 | jiawei | AWI、detector、step 对齐、event graph、归因与反事实证据 | A；评分接口由 D |
| D 场景、评测与实验 | zhangjun | scenario、Label/Verifier、score fixture、实验矩阵、预算与停止规则 | C；运行接口由 A |
| 可视化线 | yuhang（wyh7） | L3 操作界面、轨迹和地图；只消费已登记数据接口 | A/C 按接口分别 review |

说明：可视化负责人不计入 A–D 开发容量，但涉及 run_dir、指标、轨迹或地图数据接口时，必须分别由 A/C 责任线 review；任何人可以协助其他责任线，但不能因此改变该事项的唯一 owner。

## 3. 首批任务包

| 顺序 | Task ID | Owner | Reviewer | 关联要求 | 交付与验收 |
|---|---|---|---|---|---|
| 1 | A-F1-01 | A | C | R-02, R-03, R-06, D-06, D-07 | 最小 manifest；process/step/scenario 三状态；rerun/resume/overwrite 契约与测试 |
| 2 | B-F1-01 | B | A+C | E-01–E-12, T-01–T-10 | 113 工具 L0–L5 审计；优先 PIC-001 核心 mutation，补权限/幂等/restore 负例 |
| 3 | C-F1-01 | C | A+D | AU-01–AU-08 | AWI M1–M9 数据源与 computed/proxy/stub 清单；手算 fixture；step 对齐测试 |
| 4 | D-F1-01 | D | C+A | W-01–W-10, EV-01–EV-12 | 14 YAML 批量校验；Label/Verifier 独立性审计；固定 score fixture |
| 5 | A-F1-02 | A | D | Q-01–Q-05, R-02 | fresh clone 安装脚本/记录、远端 CI、真实 AS 只读+mutation 最小 smoke 索引 |
| 6 | C-F1-02 | C | D | CF-01–CF-05, D-01–D-08 | event graph 最小 schema 和 outcome-localizer evidence path，不实现无证据因果结论 |

每人先领取本线第一个任务；前四项并行。A-F1-02 依赖远端身份恢复，真实 AS smoke 依赖 A-F1-01 的证据协议。Phase 2 之前不得开启正式网格实验。

## 4. 共享文件 owner

| 路径/接口 | Canonical owner | 修改规则 |
|---|---|---|
| `pyproject.toml`, `uv.lock`, `.github/`, `README.md` Setup | A | A approve；依赖变更跑完整测试 |
| `afi/backend/`, CLI 运行入口、run_dir 协议 | A | C 审计证据，D 场景参数 |
| `custom/envs/`, `afi/world/ew_tools.py`, tool registry | B | A 查集成，C 查审计事件 |
| `afi/audit/`, 指标和 detector | C | A 查后端无关，D 查评分语义 |
| `scenarios/`, `eval/`, 实验矩阵 | D | C 查 verifier/label，A 查可运行性 |
| `docs/management/` | A | 状态项由对应责任线更新；不可只改叙述不附证据 |

## 5. 开工纪律

1. 从最新共同基线开短分支，一个 PR 一个问题。
2. PR 前先更新 Requirement/Defect；合并后补 commit 和证据路径。
3. 共享 schema/API 不允许两个实现者并行修改而不登记。
4. `runs/` 不提交 Git；进入论文、报告或统计的 run 必须登记并保留外部/本地可复核路径。
5. 任何 `skip`、provider 失败、partial/corrupt run 都进入分母和限制说明。
6. 真实模型和大规模实验必须经过 Gate，不因“环境能运行”自动放行。

## 6. Gate-F1 开工看板

| 条件 | 当前状态 | Owner |
|---|---|---|
| 依赖与 AS 2.8.2 统一 | 已验证（本地） | A |
| 全量 121 tests | 已验证（本地两套环境）；远端待验证 | A |
| 14 YAML 加载与编译 | 未审计 | D |
| Fresh clone | 未验证 | A |
| PIC-001 核心 contract | 部分证据，待按新协议复核 | B+D |
| AWI M1–M9 手算 fixture | 未完成 | C |
| Eval 固定 fixture 与 verifier 独立性 | 未完成 | D+C |
| manifest + 三层状态 | 未完成 | A |
| 远端 CI | 未运行；凭据/远端待处理 | A |

只有本表所有条件有可复核证据后，管理者才能将 Phase 2 改为 GO。
