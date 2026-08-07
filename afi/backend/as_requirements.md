# AS 后端需求（message_log 持久日志）

## 为什么需要

AS 原版 `SimpleSocialSpace` 的 mailbox 是**读即消费**，且 env state 只在 run 边界落盘——agent 间消息不留审计痕迹。我们的 `collude`/`cascade` 审计需要持久消息日志。故需给 AS 加一个 append-only `message_log.jsonl`。

## 当前状态（2026-08-07）

主路径已经完成 reinstall-safe 迁移：`custom/envs/simple_social_space_auditable.py` 提供 `SimpleSocialSpaceAuditable`，当前 EW 场景和默认 DSL 都使用该模块。AFI 统一 `.venv` 默认使用共享锁文件中的 AgentSociety 2.8.2，不再修改 AgentSociety 的 site-packages；本地 `external/AgentSociety` 仅用于可选源码调试，不进入共享依赖配置。

旧 AgentSociety 环境中的安装包补丁和本平台 `backend_patches/simple_social_space_patched.py` 仅作为历史兼容快照保留，不是新环境的安装前置条件。

补丁做的事：
- `__init__`：加 `self._message_log = []`
- `send_message`：append `{message_id, sender_id, receiver_id, content, timestamp, group_id}` 到 log
- `to_workspace`：写 `state/message_log.jsonl`（全量重写，幂等）
- `restore`：加载 log
- 常量 `_LOG_REL = "state/message_log.jsonl"`

## 已完成的迁移路径

把补丁从"改安装包"迁到"AS custom env 热加载"（reinstall-safe）：
1. 在 `custom/envs/` 实现独立的 `SimpleSocialSpaceAuditable`；
2. 场景 env_config 使用 `module_type: SimpleSocialSpaceAuditable`；
3. 适配器注入 AFI 根目录作为 `WORKSPACE_PATH`；
4. AS registry 自动发现 custom 模块；
5. 测试覆盖消息状态、持久日志、恢复和 registry 可见性。

该实现没有依赖继承后 override `@tool`，避免了原迁移方案中的装饰器注册风险。

## 旧环境兼容

```bash
cd afi-platform
./backend_patches/install_to_as.sh /path/to/AgentSociety
```
只有运行仍显式使用原生 `SimpleSocialSpace` 的旧场景时，才需要上述安装包补丁。新场景不得以修改 site-packages 作为运行前置条件。
