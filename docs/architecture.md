# inventory-core 系统架构设计

> **状态**：已确认架构基线（仅保留架构设计，具体功能按 `native-engineer` 插件需求流程分批迭代落地）

## 1. 设计目标与已确认决策

- **定位**：极简、可扩展的 TypeScript 库存管理核心系统，同时作为 `native-engineer` 产研测运一体化工程流程的实践项目。
- **项目形态**：**后端 + 简易前端**一体单仓结构（`server/` + `web/`）。开发期 Vite 代理 `/api` 联调；生产期由 Express 单端口直接托管 `web/dist` 静态产物，做到极简部署。
- **ORM 与双库策略**：选用社区最通用的 **TypeORM**，以同一套 Entity 模型同时支持：
  - **SQLite**（`better-sqlite3`）：零外部依赖、单文件持久化，适合快速启动与轻量单机部署。
  - **MySQL 8**（`mysql2`）：连接池与常规运维体系，适合多人协作与生产部署。
  - 仅通过环境变量 `DB_TYPE=sqlite|mysql` 无缝切换。
- **鉴权方式**：**最简账号密码鉴权**（`users` 表 + Node 原生 `crypto.scrypt` 加盐哈希 + JWT Bearer Token），启动自动初始化管理员账号，并将登录用户自动记录为库存流水操作人。

---

## 2. 技术选型（社区最通用组合）

| 层级 | 选型 | 理由 |
| :--- | :--- | :--- |
| **运行时 & 语言** | Node.js 20+ (LTS) + TypeScript 5 | 社区标准，强类型保障接口与领域模型一致 |
| **后端 Web 框架** | Express 5 + Zod | 生态最通用、零魔法、Zod 统一完成运行时参数校验与 TS 类型推导 |
| **ORM & 双库驱动** | TypeORM + `better-sqlite3` + `mysql2` | 相比 Prisma（单 provider 限制）与 Drizzle（方言独立表构建器），TypeORM 允许一套 Entity 无缝兼容 SQLite 与 MySQL |
| **鉴权与安全** | `jsonwebtoken` + `node:crypto` (`scrypt`) + `helmet` | 极简账号密码登录，无原生加密库编译负担 |
| **日志 & 文档** | `pino` + `swagger-ui-express` | 结构化 JSON 日志 + `/docs` 可视化接口调试 |
| **简易前端** | React + Vite + TypeScript | 社区最通用轻量组合，构建产物可直接由后端托管 |
| **自动化测试** | Vitest + Supertest | 利用 SQLite `:memory:` 毫秒级执行接口集成测试 |

---

## 3. 系统分层与部署架构

采用经典的 **按业务模块组织的三层架构（Modular Layered Architecture）**：

```mermaid
flowchart TD
    Browser["浏览器 (React 简易管理前端)"] -->|"生产: 同源静态资源 + /api\n开发: Vite 代理 /api"| Express["Express Server (:3000)"]
    Express --> Middleware["全局中间件 (日志 / Helmet / JWT 鉴权 / Zod 校验 / 统一异常)"]
    Middleware --> Controller["Controller / Routes 层 (HTTP 路由与参数解析)"]
    Controller --> Service["Service 业务层 (库存规则 / 事务编排 / 防超卖 / 幂等)"]
    Service --> TypeORM["TypeORM DataSource Factory"]
    TypeORM -->|"DB_TYPE=sqlite"| SQLite["SQLite (./data/inventory.db, WAL 模式)"]
    TypeORM -->|"DB_TYPE=mysql"| MySQL["MySQL 8 (mysql2 连接池)"]
```

---

## 4. 核心领域模型（5 张表）

预置 5 张核心表，既支持单仓极简使用（系统自动初始化默认主仓），也天然兼容多仓调拨扩展：

```mermaid
erDiagram
    USERS {
        int id PK
        string username UK "登录账号"
        string password_hash "scrypt 加盐哈希"
        string display_name "显示名称"
        string role "ADMIN | USER"
        string status "ACTIVE | INACTIVE"
        datetime created_at
        datetime updated_at
    }

    WAREHOUSES ||--o{ INVENTORIES : "stores"
    PRODUCTS ||--o{ INVENTORIES : "tracked_in"
    WAREHOUSES ||--o{ STOCK_MOVEMENTS : "occurs_at"
    PRODUCTS ||--o{ STOCK_MOVEMENTS : "moves"

    PRODUCTS {
        int id PK
        string sku UK "商品编码(唯一)"
        string name "商品名称"
        string category "分类(可选)"
        string unit "计量单位(个/件/箱)"
        int safety_stock "低库存预警阈值"
        string status "ACTIVE | INACTIVE"
        text description "商品说明(可选)"
        datetime created_at
        datetime updated_at
    }

    WAREHOUSES {
        int id PK
        string code UK "仓库编码(唯一)"
        string name "仓库名称"
        string address "地址(可选)"
        boolean is_default "是否默认仓库"
        string status "ACTIVE | INACTIVE"
        datetime created_at
        datetime updated_at
    }

    INVENTORIES {
        int id PK
        int product_id FK "商品ID"
        int warehouse_id FK "仓库ID"
        int quantity "当前可用库存(非负)"
        int version "乐观锁版本号"
        datetime updated_at
    }

    STOCK_MOVEMENTS {
        int id PK
        string movement_no UK "业务流水单号"
        string type "IN | OUT | ADJUST | TRANSFER_IN | TRANSFER_OUT"
        int product_id FK "商品ID"
        int warehouse_id FK "仓库ID"
        int quantity_delta "变动数量(正入负出)"
        int before_quantity "变动前数量"
        int after_quantity "变动后数量"
        string reference_no "外部关联单号(可选)"
        string idempotency_key UK "幂等键(防重复提交)"
        string operator "操作人(取自JWT)"
        string remark "备注"
        datetime created_at
    }
```

### 关键约束
- `inventories` 建立联合唯一索引 `UNIQUE(product_id, warehouse_id)`。
- `stock_movements` 建立索引 `(product_id, created_at)` 与 `(warehouse_id, created_at)`，为 **Append-Only（只追加）** 审计账本，禁止修改或物理删除。

---

## 5. 双数据库兼容与防超卖机制

### 5.1 SQLite 与 MySQL 跨库兼容规范

| 维度 | 统一跨库设计 |
| :--- | :--- |
| **列类型** | 所有 `@Column` 显式声明通用类型（`varchar` / `int` / `boolean` / `text` / `datetime`），禁用方言特有 `ENUM` |
| **模糊查询** | 统一使用标准 `LIKE`（SQLite ASCII 与 MySQL `utf8mb4` 默认均大小写不敏感），禁用 PostgreSQL `ILIKE` |
| **时间与时区** | 统一按 UTC `datetime` 存储，前端按本地时区格式化展示 |
| **数量类型** | 默认整数 `int`（如后续需求涉及小数计量，统一按最小单位整数存储，避免浮点精度误差） |
| **SQLite 初始化** | 初始化连接后自动执行 `PRAGMA journal_mode = WAL;`、`PRAGMA foreign_keys = ON;`、`PRAGMA busy_timeout = 5000;` |
| **MySQL 字符集** | 固定使用 `charset: 'utf8mb4'`、`timezone: 'Z'` |

### 5.2 跨库通用的并发防超卖事务

SQLite 不支持 `SELECT ... FOR UPDATE` 行锁语法。为保持双库逻辑 100% 一致，出库与调拨扣减统一采用 **条件原子更新（Conditional Atomic Update）**：

```mermaid
sequenceDiagram
    participant API as Outbound / Transfer API
    participant Svc as InventoryService
    participant DB as Database (SQLite / MySQL)

    API->>Svc: 出库请求 (productId, warehouseId, qty, idempotencyKey)
    Svc->>DB: BEGIN TRANSACTION
    opt 携带 idempotencyKey
        Svc->>DB: 按 idempotency_key 查询 stock_movements
        DB-->>Svc: 已存在则直接返回原结果（幂等）
    end
    Svc->>DB: UPDATE inventories SET quantity = quantity - :qty, version = version + 1 WHERE product_id = :pid AND warehouse_id = :wid AND quantity >= :qty
    DB-->>Svc: affectedRows
    alt affectedRows === 0
        Svc->>DB: ROLLBACK
        Svc-->>API: 409 Conflict（库存不足）
    else affectedRows === 1
        Svc->>DB: INSERT INTO stock_movements (...)
        Svc->>DB: COMMIT
        Svc-->>API: 201 Created（返回最新库存与流水单号）
    end
```

---

## 6. REST API 规范规划（后续按需求逐模块实现）

- **统一成功响应**：`{ "code": 0, "message": "ok", "data": ... }`
- **统一分页格式**：`{ "items": [], "total": 100, "page": 1, "pageSize": 20 }`
- **统一错误响应**：HTTP 状态码（`400`/`401`/`403`/`404`/`409`/`500`）+ `{ "code": 409, "error": "CONFLICT", "message": "..." }`
- **接口分组规划**：
  - 系统与文档：`GET /health`、`GET /docs`（公开）
  - 鉴权模块：`POST /api/auth/login`、`GET /api/auth/me`、`POST /api/auth/change-password`
  - 商品 SKU：`GET/POST /api/products`、`GET/PATCH /api/products/:id`
  - 仓库管理：`GET/POST /api/warehouses`、`PATCH /api/warehouses/:id`
  - 库存操作：`GET /api/inventories`、`GET /api/inventories/summary`、`POST /api/inventories/{inbound|outbound|adjust|transfer}`
  - 流水查询：`GET /api/movements`

---

## 7. 目标仓库目录蓝图

以下为后续通过 `native-engineer` 需求逐步演进形成的目标目录结构：

```text
inventory-core/
├── .native-engineer/             # Native Engineer 工程配置与项目宪章
│   ├── config.json
│   └── constitution.md
├── docs/                         # 知识库、架构设计与各需求交付文档
│   ├── INDEX.md
│   ├── architecture.md
│   └── requirements/             # 由插件流程生成的各需求 PRD/STD/测试/发布产物
├── server/                       # 后端服务（按需求逐步实现）
│   ├── src/
│   │   ├── config/               # 环境变量校验 (Zod)
│   │   ├── db/                   # TypeORM DataSource 工厂、实体、迁移、Seed
│   │   ├── common/               # 错误处理、鉴权中间件、参数校验、日志、密码哈希
│   │   ├── modules/              # auth / product / warehouse / inventory / movement
│   │   ├── docs/                 # OpenAPI / Swagger 规范
│   │   ├── app.ts                # Express 应用装配与静态前端托管
│   │   └── server.ts             # 启动入口与优雅退出
│   └── tests/                    # 单元与 SQLite :memory: 集成测试
├── web/                          # 简易 React 管理前端（按需求逐步实现）
│   └── src/
│       ├── api/                  # API 客户端与类型定义
│       ├── pages/                # 登录、总览、实时库存、商品、仓库、流水
│       └── components/           # 通用弹窗、表单、布局组件
├── .env.example                  # 环境变量模板（DB_TYPE / SQLITE_PATH / MYSQL_* / JWT / ADMIN）
├── Dockerfile                    # 单容器多阶段构建
├── docker-compose.yml            # App + MySQL 8 一键部署
└── package.json                  # npm workspaces 根配置
```

---

## 8. 环境变量与部署策略规划

```ini
PORT=3000
NODE_ENV=development
DB_TYPE=sqlite                  # sqlite | mysql
DB_SYNCHRONIZE=true             # 简易部署自动建表，生产 MySQL 配合迁移可设 false
SQLITE_PATH=./data/inventory.db
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=secret
MYSQL_DATABASE=inventory_core
JWT_SECRET=change-this-in-production
JWT_EXPIRES_IN=7d
ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin123
```

- **SQLite 简易部署**：单 Node 进程或单 Docker 容器挂载 `./data`，零外部依赖，开箱即用。
- **MySQL 生产部署**：切换 `DB_TYPE=mysql` 或使用 `docker-compose.yml` 编排应用与 MySQL 8，支持常规备份与水平扩展。
