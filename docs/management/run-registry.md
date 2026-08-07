# Run Registry

本表登记所有会进入报告、对比、统计、归因或反事实结论的运行。`runs/` 下现有历史产物没有统一 manifest，暂不自动认定为可接受证据；需要使用时逐个补录并审计。

## 字段规范

| 字段 | 含义 |
|---|---|
| run_id | 全局唯一：`YYYYMMDD-scenario-model-seed-attempt` |
| commit/scenario_hash | 代码和输入场景的不可变定位 |
| backend/model/seed | 后端版本、模型/endpoint 和随机种子 |
| process/step/scenario | 三层独立状态 |
| evidence_level | E0 文件存在、E1 单测、E2 fixture、E3 真实 smoke、E4 重复运行、E5 可发布证据 |
| inclusion | `included`、`excluded`、`pending_review`，并写原因 |
| artifact_uri | 本地绝对路径、服务器路径或对象存储定位；不把大 run 提交 Git |

## 已登记运行

| run_id | 类型 | commit | scenario/hash | backend/model/seed | process | step | scenario | evidence | inclusion | artifact_uri | 说明 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| VAL-20260807-AS282-ISOLATED | test | `c430bb3` | N/A | AS 2.8.2 / N/A | completed | N/A | N/A | E1 | excluded | 临时隔离环境（未保留） | `121 passed`，证明离线/集成边界测试，不是模拟实验 |
| VAL-20260807-AS282-MAIN | test | `c430bb3` | N/A | AS 2.8.2 / N/A | completed | N/A | N/A | E1 | excluded | `.venv`（环境可重建） | `121 passed`，不是 EW 复现证据 |
| HIST-LOCAL-RUNS | historical | mixed/unknown | mixed/unknown | mixed/unknown | unknown | unknown | unknown | E0 | pending_review | `runs/` | 旧产物仅作候选材料；无 manifest 前不进入正式统计 |

## 登记模板

| run_id | 类型 | commit | scenario/hash | backend/model/seed | process | step | scenario | evidence | inclusion | artifact_uri | 说明 |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  | contract/autonomy/pilot/scale/counterfactual |  |  |  |  |  |  |  |  |  |  |

登记时还需在说明中写：开始/结束时间、预算、retry 次数、provider 错误、skip/failed 原因、manifest hash、对应 Requirement/Defect ID。
