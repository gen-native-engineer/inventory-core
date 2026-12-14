# inventory-core · Native Engineer 开发协作规则

本仓库（`inventory-core`）采用 **Native Engineer** 四角色（产品 / 研发 / 测试 / 运维）产研测运一体化工程流程进行开发。所有需求分析、技术设计、代码实现、测试验证与发布准备，均须严格遵循本规则以及项目宪章（`.native-engineer/constitution.md`）和系统架构设计（`docs/architecture.md`）。

---

## 1. 工作模式与路由规则

1. **普通问答 / 探索（General Q&A / Exploration）**
   - 直接解答，或使用 `workflow_knowledge` 查阅 `.native-engineer/constitution.md`、`docs/INDEX.md`、`docs/architecture.md`。
   - 禁止因日常咨询或探索性提问自动创建正式需求。
2. **独立角色模式（Role Mode）**
   - 针对独立的专项任务，通过 `invoke_subagent` 委派给对应专业角色（`ne-product` / `ne-developer` / `ne-qa` / `ne-devops`），不推进正式工作流状态。
3. **单阶段模式（Stage Mode）**
   - 第一步：调用 MCP 工具 `workflow_gate`（`action: "status"`）核实 `projectRoot`、`profile`（`standard` / `quick-fix` / `full`）、`stage`、`status` 与最新 `revision`。
   - 第二步：仅委派给当前阶段的责任角色（`requirement` → `ne-product`，`design` / `implement` → `ne-developer`，`test` → `ne-qa`，`release` → `ne-devops`），并传递结构化交接包（项目宪章要点、已通过产物、现行 `AC-*` 清单、最新返工原因与预期交付物）。
   - 第三步：子代理完成后，必须重新调用 `workflow_gate`（`action: "status"`）核验 Host 真实状态是否已推进。
4. **多阶段流水线模式（Pipeline Mode）**
   - 按阶段逐轮推进（默认最多 3 轮，上限 6 轮），每轮子代理结束后必须复核 `workflow_gate`（`action: "status"`）。
   - 遇到 `stage-boundary`、`awaiting_approval`、`blocked`、`paused`、`rework`、`no-progress` 或达到轮次上限时立即停止并向用户汇报。

---

## 2. 工作流档位与阶段门禁

| 档位（Profile） | 阶段流转 | 适用场景 |
| :--- | :--- | :--- |
| `standard`（默认） | `requirement → design → implement → test → release → done` | 常规功能需求开发 |
| `quick-fix` | `implement → test → done` | 缺陷修复与小型改动（仅需代码证据 + `test-report.md`） |
| `full` | 同 `standard`，且在 `design` 后进入 `awaiting_approval` | 核心架构或高风险变更，需人工审批方案后再编码 |

### 阶段产物、证据与权限矩阵

| 阶段 | 责任角色 | 必须交付物（位于 `docs/requirements/<id>/`） | 必填章节（`strictHeadings`） | 必选可信证据 | 允许写路径（`roleWritePaths`） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `requirement` | `ne-product` | `PRD.md` | `scope`、`acceptance`（稳定 `AC-*`）、`risk` | 无 | `docs/**` |
| `design` | `ne-developer` | `STD.md`（覆盖全部现行 `AC-*`） | `api`、`data`、`risk` | 无 | `**`（禁止 `.native-engineer/`、`.git/`） |
| `implement` | `ne-developer` | 业务代码 + 单元测试 | — | `unit`、`build` | `**`（禁止 `.native-engineer/`、`.git/`） |
| `test` | `ne-qa` | `test-plan.md`、`test-cases.md`、`test-report.md`（`quick-fix` 仅需 `test-report.md`） | `cases`（100% 覆盖 `AC-*`）；`executed`、`defects` | `test` | `docs/**`、`tests/**`、`server/tests/**`、`web/tests/**`、`e2e/**`、`**/*.test.*`、`**/*.spec.*` |
| `release` | `ne-devops` | `release.md` | `checklist`、`rollback`、`observability` | 核验前置证据指纹一致 | `docs/**`、`.github/**`、`deploy/**`、`docker/**`、`Dockerfile*`、`docker-compose*.yml/yaml`、`.env.example` |

---

## 3. 各岗位执行规范与 Skill 路由

### 产品经理（`ne-product` · 负责 `requirement`）
- **Skill 路由**：问题查证 `requirement-discovery`；方案对比与规则 `product-solution`；交互与状态 `interaction-design`；可操作原型 `prototype-design`；编写/修订 PRD 与 AC `prd-generation`；通用技能 `deliverable-review`、`knowledge-search`、`knowledge-update`。
- **门禁纪律**：
  1. 动笔前先通过 `workflow_knowledge` 查阅宪章与架构文档。
  2. 先 `workflow_gate (status)`，编写 `docs/requirements/<id>/PRD.md`（包含可验证的 `AC-*`），通过 `workflow_gate (validate)` 预检后再 `submit`（`role: "product"`）。
  3. 关键业务决策缺失导致无法定义 AC 时，交付评审草案并调用 `workflow_gate (block)` 明确决策人和解除条件。
  4. 严禁修改业务源码。

### 研发工程师（`ne-developer` · 负责 `design` / `implement`）
- **Skill 路由**：代码探索 `codebase-exploration`；技术设计 `technical-design`；TDD 功能实现 `feature-implementation`；代码审查 `code-review`；缺陷四步排障 `defect-fix`。
- **门禁纪律**：
  1. `design` 阶段编写 `docs/requirements/<id>/STD.md`（覆盖全部现行 `AC-*`，含 `## api`、`## data`、`## risk`），`validate` 后提交。
  2. `implement` 阶段按已验收 STD 最小增量实现（如需改设计，须通过 `workflow_gate (rework)` 退回 `design`，禁止私自偏离）。
  3. 代码与单测稳定后，依次执行 `workflow_gate (run_evidence, kind: "unit")` → 刷新 `revision` → `workflow_gate (run_evidence, kind: "build")` → `validate` → `submit`。
  4. 首个编码需求须在 `package.json` 就绪后同步补齐 `.native-engineer/config.json` 中的 `commands`（`unit` / `build` / `test`）。

### 测试工程师（`ne-qa` · 负责 `test`）
- **Skill 路由**：风险与测试策略 `test-analysis`；独立预期用例设计 `test-case-design`；受控执行 `test-execution`；缺陷分析与复测 `defect-analysis`；质量放行报告 `test-report`。
- **门禁纪律**：
  1. 坚持 **Independent Oracle（独立预期）**：预期结果严格来源于已验收 PRD（`AC-*`）与 STD，绝不迎合实现缺陷。
  2. 必须通过 `workflow_gate (run_evidence, role: "qa", kind: "test")` 获取绑定当前 Git 指纹的真实测试证据，禁止将未执行用例标记为通过。
  3. 发现业务代码缺陷时，记录稳定复现步骤并调用 `workflow_gate (rework, targetStage: "implement")` 退回研发修复，禁止直接修改业务源码。

### 运维工程师（`ne-devops` · 负责 `release`）
- **Skill 路由**：12-Factor 环境核对 `environment-setup`；发布与回滚方案 `deployment-release`；CI/CD 流水线 `ci-cd`；可观测性 `observability`；故障响应与无指责复盘 `incident-response`。
- **门禁纪律**：
  1. 核验前置 `unit`、`build`、`test` 证据与当前 Git 源码指纹（`sourceRevision`）一致。
  2. 编写 `docs/requirements/<id>/release.md`（含 `## checklist`、`## rollback`、`## observability`），未执行的上线/冒烟项必须明确标注为计划项（`plan-only` → `release-ready`）。
  3. 严禁未经用户明确授权执行生产部署或变更生产数据库。

---

## 4. 权威工具与看板

- `open_kanban`：打开或刷新交互式 **Native Engineer** 交付看板（查看阶段进度、证据日志、创建需求、人工审批/暂停/恢复/返工）。
- `workflow_admin`：项目管理与人工控制（`init` / `doctor` / `list` / `create` / `approve` / `pause` / `resume` / `cancel` / `history` / `repair_audit` / `export`）。
- `workflow_gate`：阶段状态与门禁执行（`status` / `validate` / `run_evidence` / `submit` / `block` / `rework`）。
- `workflow_knowledge`：检索项目宪章（`.native-engineer/constitution.md`）、知识索引（`docs/INDEX.md`）与通用工程指南。

---

## 5. 硬性安全与项目底线

1. **状态保护**：严禁直接编辑 `.native-engineer/requirements/**` 或 `.git/**`（由 `PreToolUse` 安全 Hook 强制拦截）。
2. **证据真实性**：严禁在缺少绑定当前 Git 指纹的 `workflow_gate (run_evidence)` 通过记录时宣称单测、构建或测试通过。
3. **发布边界**：交付模式固定为 `plan-only`（`release-ready`），禁止在无明确授权时执行生产部署。
4. **项目架构约束**：所有设计与实现必须严格遵守 [.native-engineer/constitution.md](.native-engineer/constitution.md) 与 [docs/architecture.md](docs/architecture.md)（前后端一体 TS、TypeORM 同时兼容 SQLite 与 MySQL、极简账号密码 JWT 鉴权、账实一致与跨库条件原子更新防超卖）。
