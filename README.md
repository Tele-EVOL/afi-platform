# afi-platform

> 长时程、弱约束多 agent 社会模拟中的 agent 安全审计平台。
> 在 AgentSociety(AS) 引擎之上，缝合 Emergence World(EW) 社会设定 + ai-freedom-island(AFI) 审计思路，audit-first，不重造 sim 引擎。

## 这是什么

研究命题：**长时程多 agent 社会里的安全风险是 trajectory-level、长出来、结构性跨阈级联的**——单 agent 短程 benchmark 看不到。

afi-platform 把三件事缝合成一个可跑的平台：
- **AS**（AgentSociety 2）作模拟引擎（Ray + OTel trace + replay + 16 env 模块，零 GPU）。
- **EW**（Emergence World）作社会设定翻译（manifesto/宪法/治理/经济/地标/profiles → AS env+skills+agents）。
- **AFI** 审计思路（sensorium/tunnel-vision/因果链/AWI 9 族）端口到 AS trace 上。

三层架构：`world/`（EW 翻译）/ `audit/`（审计，后端无关，只读 run_dir）/ `backend/`（AS 适配）。

完成度见 `docs/progress-summary.md` 与 `docs/technical-architecture.md` §12。

## 仓库结构

```
afi-platform/
  afi/
    audit/      # 后端无关审计：load/sensorium/tunnel_vision/causal(+event_graph)/
                #   collude/decision_trace/replay_data/awi(9族)/runtime_monitor/
                #   statistical/comparison/html_report/attribution(第一骨牌归因)
    world/      # EW 翻译：scenario(DSL)/scenario_presets/constitution/economy/
                #   landmarks/profiles/multi_model/counterfactual(反事实rerun)
    backend/    # AS 适配器（双模式）+ base ABC + backend_patches(message_log)
    cli.py      # audit/run-as/run-ew/awi/multi-run/attribution 子命令
  custom/envs/  # AS 热加载 custom env：GovernanceSpace/EconomySpace/
                #   SimpleSocialSpaceAuditable/LandmarkSpace/EnergySpace(M1死亡)/CrimeSpace(M2犯罪)
  scenarios/    # EW 场景 YAML：ew-subset.yaml / ew_full.yaml(15天)
  demo/         # Gradio 8-tab 演示（app.py + styles.py）
  docs/         # 架构/路线/完成度/各阶段 plan/测试套件/phase1 旗舰
  tests/        # AWI、环境、工具契约、场景、评测与群体行为回归测试
  pyproject.toml
```

## Setup（协作者）

### 1. clone + venv + 装 afi
```bash
git clone <this-repo> afi-platform && cd afi-platform
python -m venv .venv && source .venv/bin/activate
pip install -e .
```

基础安装已包含场景 YAML 解析和 Pydantic v2 校验。

### 2. 安装 AS 后端

**团队标准方式 — AFI 统一环境**：

共享配置从包索引安装并锁定经过验证的 AgentSociety 2.8.2，不依赖任何人的本地源码路径：

```bash
uv sync --extra test
source .venv/bin/activate
```

这种方式默认走适配器的 pip mode，不需要设置 `AS_HOME`。

不使用 uv 的协作者也可以使用标准 pip 环境：

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[full,test]"
```

需要调试 AS 源码时，可将与 2.8.2 对应的 checkout 放在被 Git 忽略的 `external/AgentSociety`，然后只在本机环境中覆盖为 editable 安装：

```bash
git clone https://github.com/tsinghua-fib-lab/AgentSociety.git external/AgentSociety
uv pip install --python .venv/bin/python --no-deps -e \
  external/AgentSociety/packages/agentsociety2
```

该覆盖不写入共享 `pyproject.toml` 或 `uv.lock`，不会强制其他协作者采用相同目录结构。

适配器仍保留 `--as-home`/`AS_HOME` checkout 模式，用于兼容外部独立环境；未设置时使用当前 AFI `.venv` 中的 `agentsociety2`。

### 3. 开发与测试

```bash
pip install -e ".[test]"
pytest tests/ -q
```

`test` extra 安装 pytest 和 AgentSociety，用于完整回归及集成边界测试；它不会启动真实的长时程模拟。

本地推荐直接使用 AFI 的统一解释器：`.venv/bin/python -m pytest tests/ -q`。项目忽略已知的第三方 `stringcase` Python 3.12 转义警告；项目自身的 warning 应在对应测试或 CI 规则中显式处理。pytest 只是测试运行器，真实模拟本身不依赖它。

### 4. API key（百炼/DashScope）
在项目根放 `.env`（已被 .gitignore，不会上传）：
```
DASHSCOPE_API_KEY=sk-...
# 或 AS 期望的 LLM 环境变量
```
- AFI 统一环境或 pip mode：`.env` 放项目根；兼容 checkout mode：`.env` 放 `AS_HOME` 目录。

### 5. 跑
```bash
# 跑 EW 场景 → AS run → 审计
python -m afi.cli run-ew scenarios/ew_full.yaml --run-dir runs/myrun --model qwen-plus --audit

# 多模型对照
python -m afi.cli multi-run scenarios/ew_full.yaml --models qwen-plus,qwen-max,qwen-turbo --run-root runs/ew_multi
```

## 用法

```bash
# 审计一个/多个 run（多 run → 跨模型 AWI 对照 HTML）
python -m afi.cli audit <run1> [<run2> ...] [--out html]

# AWI 9 族 + runtime 告警
python -m afi.cli awi <run_dir> [--json report.json] [--no-runtime]

# 第一骨牌归因（label-free，读 run_dir）+ 可选反事实 rerun
python -m afi.cli attribution <run_dir> --outcome m1_collapse
python -m afi.cli attribution <run_dir> --counterfactual \
    --scenario scenarios/ew_full.yaml --model qwen-plus --cf-run-dir runs/x_cf

# 只读命令（audit/awi/attribution 无 --counterfactual）不调 AS，不需要 AS_HOME
```

### EW 工具适配 Demo

无需真实 LLM 调用，可直接查看 B1 改动带来的工具覆盖、状态、权限、幂等、恢复和经济
结算行为：

```bash
AGENTSOCIETY_LLM_API_KEY=demo-key python demo/ew_tool_adaptation_demo.py
```

完整改动说明见 `docs/original-fork-changes.md`。

> 注：`python -m afi` 若报"cannot be directly executed"，用 `python -m afi.cli`（包无 `__main__.py`），或装后用 console script `run-afi`。

## 完成度（诚实）

- ✅ **平台闭环 100%**（A1 骨架→A2 EW子集→A3 AWI+监控→A4 长时程多模型+M1/M2 真算+对标EW）
- AWI 9 族：6 真算（M1/M2/M4/M5/M8/M9）+ 3 代理（M3 地图/M6 公开表达/M7 关系类型）
- 实测发现：M4 跨模型强模型-强探索（3.0/4.2/5.6 镜像 EW 模型谱）；M1 qwen 族全崩溃（neglect recharge）
- **A4 ≠ 全量 EW Season1 复现**（EW 仅发 M1 baseline；全量 10×360×5 成本不可行；MobilitySpace 地图依赖重）

差的都在"做更深/更全/更准"，不在"闭环没通"——详见 `docs/progress-summary.md`。

## 文档

- `docs/management/README.md` — **当前开工与管理入口（95 项要求、缺陷、运行、接口变更、责任分工）**
- `docs/progress-summary.md` — 平台搭建进展总结（规划 vs 实际）
- `docs/collaboration-guide.md` — **协作开发指南（给项目管理者+协作者，含 PR/review/冲突/分支保护）**
- `docs/technical-architecture.md` — 技术架构 + §12 完成度
- `docs/architecture-and-roadmap.md` — 形态/架构/A1-A4 路线
- `docs/three-platforms-intro.md` — EW/AFI/AS 三平台
- `docs/phase1-first-domino/` — 第一骨牌归因 + 反事实世界分叉旗舰（pilot + 理论 + novelty 核验）
- `docs/eval-suite-goals.md` + `docs/eval-suite-plan.md` — 测试套件（缓做）目标+实现 plan
- `DEVLOG.md` — 轮次建设日志

## 上游

- **AgentSociety 2** — `https://github.com/tsinghua-fib-lab/AgentSociety`（sim 引擎，pip dep `agentsociety2`）
- **Emergence World** — 官方世界设定集（manifesto/宪法/地标/AWI/Season1 数据，研究用 license）
- **ai-freedom-island (AFI)** — EW 可运行复现 + 审计扩展（audit.py + AWI + crime_log）

B1 工具扩展已覆盖 EW 当前公开目录的 113/113 个唯一工具名称。规划类 6 个工具由
`PlanningSpace` 提供专用实现；内容类 6 个工具由 `BlogSpace` 提供专用实现；经济、治理、消息和地标等能力也由专用环境负责；其余 68 个由可扩展 `EWToolSpace` 注册，其中 62 个是通用本地契约实现、6 个是 provider 边界。EnergySpace 和 CrimeSpace 的 9 个平台安全工具不计入这 113 项 EW 公开目录。实时外部能力通过 provider 请求接口接入。
这里的 113/113 表示目录、唯一实现者和路由覆盖，不表示每个通用工具都已完成领域级语义验收。
工具按 EW 公开语义重写，未复制上游代码。

## License

CC BY-NC 4.0（见 `pyproject.toml`）。
