# Schema / API / Metric Change Log

任何影响场景 YAML、工具契约、环境状态、trace/replay、run manifest、审计指标、Eval 标签/评分或可视化数据接口的变化，都要在合并前登记。

| Change ID | 日期 | 范围 | 变更 | 兼容性/迁移 | Owner | Reviewer | 状态/证据 |
|---|---|---|---|---|---|---|---|
| DEP-001 | 2026-08-07 | `pyproject.toml`, `uv.lock` | 基础依赖正式声明 PyYAML/Pydantic；`test/full` 统一 | 删除不存在的 `yaml` extra；协作者重建 `.venv` | A | C | `1268357`, `c430bb3`; 121 tests |
| BACKEND-001 | 2026-08-07 | AgentSociety boundary | 正式共享版本锁定 `agentsociety2==2.8.2` | 本地 2.7.0 仅 legacy，不进入 lock/提交 | A | C | `c430bb3`; 两套环境验证 |
| MGMT-001 | 2026-08-07 | 项目治理 | 引入 Requirement/Defect/Run/Schema 四层管理 | 后续 PR 必须关联 ID；旧进度文档降为历史参考 | A | C | 本次开工基线 |
| RUN-001 | 待实现 | run_dir | 最小 manifest 与 process/step/scenario 状态 | 旧 run 进入 `pending_review`；loader 必须报告缺失 | A | C | A-F1-01 |
| METRIC-001 | 待审计 | AWI M1–M9 | 固化公式、时基和 computed/proxy/stub/degenerate 标签 | 旧报告需按新质量标签重算或注明不可比 | C | A+D | C-F1-01 |
| EVAL-001 | 待审计 | Label/Verifier/Score | 固化独立性、分母和 dropped seed 规则 | 旧 score 如无法复原分母则不得混入新基准 | D | C | D-F1-01 |

## 登记要求

1. PR 描述引用 Change ID，并说明 breaking/non-breaking。
2. Breaking change 必须提供迁移脚本、loader 兼容或明确弃用范围。
3. 指标公式、阈值、时基或质量标签变化视为 schema 变化，不能只写在报告里。
4. 可视化只消费版本化接口；不得直接依赖某个临时 run 的偶然字段。
