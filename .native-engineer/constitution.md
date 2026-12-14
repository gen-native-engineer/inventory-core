# inventory-core 工程宪章

> 本文件由 `.native-engineer/constitution.md` 维护，作为产品（`ne-product`）、研发（`ne-developer`）、测试（`ne-qa`）与运维（`ne-devops`）全流程的共享架构约束与质量红线。

## 1. 技术栈与架构边界

- **形态与语言**：前后端一体 TypeScript 单仓（`server/` 后端 + `web/` 简易管理前端），Node.js 20+ LTS，生产支持后端单端口静态托管前端产物。
- **后端栈**：Express + TypeScript + Zod 参数校验 + **TypeORM** + Swagger UI（`/docs`）。
- **前端栈**：React + Vite + TypeScript，保持极简轻量，不引入重型 UI 框架。
- **双数据库兼容（强约束）**：一套 TypeORM Entity 同时支持 **SQLite**（`better-sqlite3`，单文件简易部署）与 **MySQL 8**（`mysql2`，生产部署），通过环境变量 `DB_TYPE=sqlite|mysql` 无缝切换。
  - 严禁使用方言专属语法或类型（如 MySQL 原生 `ENUM`、PostgreSQL `ILIKE`、`SELECT ... FOR UPDATE` 强依赖）；所有 `@Column` 必须显式声明通用类型。
- **鉴权方式**：极简账号密码鉴权（`users` 表 + `node:crypto` `scrypt` 加盐哈希 + JWT Bearer Token），启动自动初始化管理员账号。

## 2. 库存核心不变量

- **账实一致**：任何库存变动必须在同一数据库事务内原子更新 `inventories` 并追加 `stock_movements` 流水；流水表只追加（Append-Only），禁止修改或删除。
- **跨库防超卖**：出库/调拨扣减必须采用条件原子更新（`WHERE product_id = ? AND warehouse_id = ? AND quantity >= ?`），确保在 SQLite 与 MySQL 下均不出现负库存。
- **幂等与审计**：库存写操作支持 `idempotencyKey` 防重放，并自动记录当前登录用户为 `operator`。

## 3. 交付与安全红线

- **验收标准（AC）**：使用可观测条件（EARS / Given-When-Then）编写，拒绝模糊描述；所有 AC 须可追溯至设计文档与测试用例。
- **测试要求**：核心业务与边界/异常路径（含防超卖、幂等、鉴权、双库配置）必须通过自动化测试，优先基于 SQLite `:memory:` 执行快速集成测试；首个编码需求须补齐 `.native-engineer/config.json` 中的 `unit` / `build` / `test` 命令。
- **安全合规**：严禁将真实密钥、密码或数据库文件提交至 Git；数据模型或接口变更必须提供兼容说明与回滚方案。
