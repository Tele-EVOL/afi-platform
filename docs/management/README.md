# afi-platform 开工管理入口

> 生效日期：2026-08-07  
> 设计基线：[`../0807收尾/overall-design-and-quality-audit-baseline-20260807.md`](../0807收尾/overall-design-and-quality-audit-baseline-20260807.md)  
> 执行计划：[`../0807收尾/revised-execution-plan-and-team-division-20260807.md`](../0807收尾/revised-execution-plan-and-team-division-20260807.md)

这里是后续开发、审计和实验的唯一开工入口。总体设计定义“要做到什么”，本目录记录“谁负责、做到哪里、证据在哪里”。旧进度文档只作历史材料，不能覆盖这里的状态。

## 四层管理关系

1. **设计要求**：95 项 Requirement ID，见 [`requirement-audit-matrix.md`](requirement-audit-matrix.md)。
2. **缺陷与任务**：P0–P3 问题、owner、reviewer 和关闭证据，见 [`defect-board.md`](defect-board.md)。
3. **运行证据**：所有被报告或进入统计的运行，见 [`run-registry.md`](run-registry.md)。
4. **接口演进**：schema、API、指标语义和证据协议变化，见 [`schema-api-change-log.md`](schema-api-change-log.md)。

责任人与首批任务统一见 [`kickoff-baseline-20260807.md`](kickoff-baseline-20260807.md)。

## 状态规则

- Requirement：`未审计` → `部分满足` → `已验证`；只有存在可复核证据才能进入 `已验证`。
- Defect：`Open` → `In Progress` → `Resolved`；关闭必须填写 commit、测试或运行证据。
- Run：同时记录 `process_status`、`step_status`、`scenario_status`，禁止用进程成功替代场景通过。
- Schema/API：合并前先登记；破坏兼容性的修改必须写迁移方式和 reviewer。

## 每个 PR 的最低要求

- 关联至少一个 Requirement ID 或 Defect ID；
- 指定唯一 owner 和非本人 reviewer；
- 说明能力成熟度变化以及测试/真实运行证据；
- 若改变 schema/API/指标语义，先更新 change log；
- 不把 fixture、stub、proxy、process completed 写成真实能力或研究结论。

## 当前放行结论

- **GO**：Phase 0/Phase 1 的离线审计、fixture、工程收敛和证据协议开发。
- **NO-GO**：Phase 2 真实后端集成、Phase 3 pilot、Phase 4 大规模实验及正式研究结论。
- 升级条件以执行计划中的 Gate-F1/F2/F3 为准，不以测试数量或功能文件数量代替。
