# inventory-core

> Inventory World 的 **业务内核**：商品、供应商、仓库、库存、采购、补货、销售与规则计算的**唯一权威来源**。确定性计算在这里，不在模型里。

[![status](https://img.shields.io/badge/status-design--baseline-inactive.svg)](#-实现状态)
`TypeScript` · `Node.js` · `SQLite` · `REST / OpenAPI` · `模块化单体`

---

## 这是什么

三个仓库围绕同一个虚拟企业经营场景协作：`native-engineer` 出人（Agent），`inventory-simulation` 出环境（城市、时间、消费者），本仓库出**业务账本**。

它维护所有业务数据，并对外提供统一 API 与确定性计算能力：

- **主数据**：世界、城市、商品、供应商、仓库、供货关系；
- **库存**：可售、预占、在途、批次、效期、流水；
- **交易**：采购单与收货、补货单与调拨出入库、销售单与缺货记录；
- **策略**：预测、安全库存、订货/补货规则、库存预警、规则版本；
- **分析**：缺货率、周转、损耗、利润。

## 架构位置

```mermaid
flowchart LR
    SIM["inventory-simulation<br/>世界 / 时间 / 消费者"] -->|销售、采购、补货、收货| CORE["inventory-core<br/>:3000"]
    AGENT["native-engineer<br/>业务 Agent"] -->|查询 + 审批后写入| CORE
    CORE -->|权威数据 / 指标| SIM
    CORE --> DB[("SQLite<br/>./data/core/inventory.db")]
```

**不共享数据库**。跨系统只走 REST，靠 `world_id` / `tick` / `idempotency_key` / `trace_id` 对齐。

## 职责边界

| 做 | 不做 |
|---|---|
| 库存扣减、预占、在途、批次与流水，事务内一致 | 不生成消费者需求，不掷骰子决定销量 |
| 订货、补货、分摊、预测、安全库存的确定性计算 | 不让大模型给出最终库存变更 |
| 订单状态机与单调的业务时间（`tick`） | 不读取服务器系统时间来计算模拟业务 |
| 保存未满足需求，避免缺货导致销量失真 | 不存地图、建筑坐标等世界状态 |

## 技术栈

| 层 | 方案 | 状态 |
|---|---|---|
| 语言 / 运行时 | Node.js + TypeScript | 已确认 |
| HTTP | Fastify（建议）+ Zod 校验 | 建议 |
| 持久化 | SQLite，单实例、受控写入 | 已确认 |
| ORM / 访问层 | Drizzle ORM 或轻量 SQL Repository | **待选** |
| 接口描述 | OpenAPI + 类型生成 | 已确认 |
| 测试 | Vitest（单元/集成）、fast-check（属性，建议） | 建议 |

V1 是**模块化单体**：先打通业务链路，Java / MySQL / ES / Kafka 是后续按真实瓶颈演进的目标，不是前置依赖。

## 分层

```text
HTTP / DTO   →  Application   →  Domain    →  Repository  →  Storage
OpenAPI        用例/事务/幂等     库存/单据/规则   SQLite 实现    流水/余额/计算记录
校验/认证
```

领域计算与 HTTP、数据库解耦：引擎是纯函数，可脱离数据库单测，也为将来换语言重写保留边界。

## 领域模块

| 模块 | 业务能力 | 关键设计 |
|---|---|---|
| Master Data | 商品、城市、仓库、供应商及供货关系 | 区分商品主数据与城市/仓库经营关系 |
| Inventory | 可售、预占、在途、批次、效期、流水 | 余额与流水在同一事务更新 |
| Purchase | 订货规则、采购建议、采购单、供应商收货 | 状态机；数量与供货能力校验 |
| Replenishment | 补货规则、需求计算、分摊、调拨出入库 | 总仓预占；出库与收货独立 |
| Sales | 消费者购买、部分成交、缺货 | 持久化请求量与成交量，防止销量失真 |
| Forecast / Policy | 预测、安全库存、预警、规则版本 | 按 city / warehouse / SKU / 生效区间匹配 |
| Analytics | 缺货、周转、损耗、利润 | 统一指标定义与时间范围 |
| Simulation Context | `world`、模拟时间、幂等、快照 | 业务用例不读系统时间 |

## 计算引擎：先纯函数，再业务编排

```ts
type PlanInput = {
  worldId: string; warehouseId: string; skuId: string;
  onHand: number; reserved: number; inboundEligible: number;
  forecastDuringProtectionPeriod: number; safetyStock: number;
  ruleVersion: string;
};

// 保护期 = 提前期 + 订/补货复核周期
const inventoryPosition = onHand - reserved + inboundEligible;
const rawNeed = Math.max(0, forecastDuringProtectionPeriod + safetyStock - inventoryPosition);

// 再执行起订量、规格、供应能力、容量与分摊约束
// trace: input -> rawNeed -> adjustedNeed -> finalQty
```

每次计算都必须留下可解释的 trace，供 Agent 引用和复盘。

**尚未定稿的规则**（实现前必须确认）：在途计入的时间窗、批次过期如何扣减、负库存策略、订货规格与起订量的优先级、总仓需求来源（V1 以仓网预测/未覆盖补货需求建模，避免同一需求重复累计）。

## 订单状态机与库存动作

| 单据 | 状态流转 | 库存影响 |
|---|---|---|
| 采购单 | `CREATED → CONFIRMED → IN_TRANSIT → RECEIVED / PARTIAL / CANCELLED` | 确认形成预计在途；收货增加总仓实物；短装关闭剩余在途 |
| 补货单 | `CREATED → RESERVED → SHIPPED → RECEIVED / PARTIAL / CANCELLED` | 预占减少可用；出库减少总仓实物并形成运输在途；收货增加前置仓实物 |
| 销售单 | `CREATED → FULFILLED / PARTIAL / STOCKOUT` | 按可售量成交；记录未满足需求；重试不得重复扣减 |

## 数据模型要点

核心实体：`inventory_balance` / `inventory_batch` / `inventory_ledger` / `inventory_reservation`、`purchase_order` / `purchase_item`、`replenishment_order` / `replenishment_item`、`sales_order` / `sales_item`、`forecast` / `policy_rule` / `rule_version` / `plan_run` / `plan_result`、`idempotency_record` / `operation_log` / `business_event`。

| 对象 | 约束 |
|---|---|
| 库存余额 | 唯一键 `(world_id, warehouse_id, sku_id)`；数量用整数最小单位，金额用整数分 |
| 库存流水 | `ledger_id`、`business_id`、`movement_type`、`before_qty`、`delta_qty`、`after_qty`、`tick`、`trace_id`；**只追加** |
| 规则 | `rule_id + version`，生效时间与匹配优先级明确；历史计算保留版本与输入快照 |
| 单据 | 稳定业务 ID，同世界唯一；状态迁移受控；已完成操作重放返回原结果 |
| 数据库 | `foreign_keys=ON`（每连接）、WAL、`busy_timeout`、短写事务、迁移脚本版本化 |
| 时间 | ISO 8601 带偏移或统一 UTC；业务时钟与审计时间**分列**；`tick` 单调推进 |

> 流水是核心：每次库存变化都要记「变更前 / 变化量 / 变更后 / 业务单据 / 仓库 / 商品 / `world_id` / `simulation_time`」。**禁止只改余额不留流水。**

SQLite 的 WAL 并不等于多写者并行。V1 单实例核心 + 受控写入；何时迁移 MySQL 由压测决定。备份走 SQLite 的一致性备份机制，不要直接复制运行中的数据库文件。

## API 契约（拟定）

统一响应结构、错误码、分页与请求追踪 ID；写操作支持幂等键。

| 方法 | 路径 | 用途 |
|---|---|---|
| `POST` | `/v1/worlds` | 创建业务世界 |
| `GET` | `/v1/worlds/{id}/inventory` | 查询库存 |
| `POST` | `/v1/worlds/{id}/warehouses` | 建仓时创建业务资料 |
| `POST` | `/v1/worlds/{id}/sales/orders` | 提交消费者需求，返回成交与缺货 |
| `POST` | `/v1/worlds/{id}/purchase/calculate` · `/purchase/orders` | 采购建议、采购单 |
| `POST` | `/v1/worlds/{id}/replenishment/calculate` · `/replenishment/orders` | 补货建议、补货单 |
| `POST` | `/v1/worlds/{id}/shipments/{id}/dispatch` · `/receive` | 出库、采购/调拨收货 |
| `GET` | `/v1/worlds/{id}/ledger` · `/forecasts` · `/analytics` | 业务证据与经营指标 |
| `PATCH` | `/v1/worlds/{id}/rules/{ruleId}` | 经授权、带版本检查的策略修改 |

```http
POST /v1/worlds/world-01/sales/orders
Idempotency-Key: world-01:tick-320:consumer-18:order-01
X-Trace-Id: sim-run-01-tick-320
Content-Type: application/json

{ "simulationTime": "2026-12-01T08:00:00+08:00", "tick": 320,
  "warehouseId": "FC-02", "items": [{ "skuId": "WATER-01", "requestedQty": 12 }] }
```

```json
{ "orderId": "SO-320-18-01", "status": "PARTIAL",
  "items": [{ "skuId": "WATER-01", "requestedQty": 12, "fulfilledQty": 8, "lostQty": 4 }],
  "ledgerIds": ["L-198"], "traceId": "sim-run-01-tick-320" }
```

幂等语义：幂等记录与库存事务**一起提交**；同 key 同请求返回原结果，同 key 不同内容返回 `409`；规则修改用 `expectedVersion`，过期审批拒绝执行；所有读写校验 `world` 权限。

## 业务不变量

- 实物库存 ≥ 0，预占不超过可用库存约束。
- 销售量 ≤ 请求量且 ≤ 可售库存。
- 总仓出库量不超过有效预占与库存。
- 调拨在途不重复计入总仓或前置仓实物。
- 余额变化与流水净变化一致。
- 不同 `world_id` 严格隔离。
- 过期商品不能正常销售。

## 测试与门禁

| 层级 | 工具（建议） | 重点 |
|---|---|---|
| 单元 | Vitest | 订补货纯函数、取整、分摊、时间边界 |
| 模块集成 | Vitest + 临时 SQLite | 事务、流水、部分收货、幂等、过期批次 |
| 契约 | OpenAPI 校验 + 类型生成 | 请求响应一致、错误码、版本兼容 |
| 端到端 | Playwright + HTTP 场景 | 建仓→采购→收货→补货→销售→缺货诊断 |
| 属性 | fast-check | 库存守恒、不超分摊、数量非负、多 world 隔离 |

CI 门禁：类型检查、Lint、单元与集成测试、迁移脚本在空库与历史版本均可执行、接口 schema 兼容检查、固定场景 30 天回归、人工 Review。

## 本地运行（规划）

```text
Inventory Core API   :3000
SQLite               ./data/core/inventory.db
环境变量              .env.example 提供，敏感值运行期注入，不提交 Git
日志字段              service / world_id / run_id / tick / trace_id / operation / duration_ms
监控关注              SQLite busy、tick 延迟、错误率、请求耗时
```

编排方式为各仓库独立安装测试，集成环境用 Docker Compose 或脚本联合启动。

## 里程碑

| 阶段 | 本仓库交付 |
|---|---|
| M0 | TypeScript + SQLite 事务验证、迁移与仓储边界原型 |
| M1 | 商品、仓库、供应商、库存基础资料 |
| M2 | 采购、调拨、销售、到货；连续经营 30 天 |
| M3 | 预测、安全库存、规则版本、分摊；固定场景回归 |
| M4 | 业务查询 API 与 MCP 工具化、审批后的规则变更 |
| M5 | 多城市、多仓、复杂分摊与性能验证 |

## 实现状态

**仓库当前为空，尚无任何代码。** 本 README 依据 [产品方案](../doc/product-architecture.html)（系统二）与 [技术方案](../doc/technical-architecture.html)（第 04、07、08 章）编写，是 V1 设计基线。

标注为「建议」「待选」的部分（Fastify、Drizzle、测试库）将在 M0 的小型验证项目后定版；接口路径与 schema 也会在开发前固化。

## 相关文档

- [产品架构与技术架构设计](../doc/product-architecture.html) — 系统二模块划分、订/补货引擎步骤、API 目录
- [三系统技术架构方案](../doc/technical-architecture.html) — 第 07 章数据模型、第 08 章接口契约
- 兄弟仓库：[native-engineer](../native-engineer/) · [inventory-simulation](../inventory-simulation/)

> 上述 `../doc/` 链接位于三个仓库之外的工作区根目录，克隆单个仓库时不可达。
