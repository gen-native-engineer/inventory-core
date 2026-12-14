# inventory-core

基于 TypeScript 设计的极简库存管理系统（前后端一体 + TypeORM 双库支持 SQLite / MySQL + 极简账号密码鉴权）。

本项目基于 **[Native Engineer](../native-engineer)** 产研测运一体化工程流程进行迭代开发：当前仓库仅保留**架构设计与工程基座**，后续所有功能均通过插件提交需求，按 `产品 (ne-product) → 研发 (ne-developer) → 测试 (ne-qa) → 运维 (ne-devops)` 闭环交付。

## 文档入口

- [系统架构设计](docs/architecture.md)
- [项目知识索引](docs/INDEX.md)
- [项目工程宪章](.native-engineer/constitution.md)

## 使用 Native Engineer 流程开发

在仓库根目录执行环境体检（确认配置、Git 指纹、宪章与知识索引就绪）：

```powershell
node D:\gitdata\native-engineer\plugins\native-engineer\dist\cli\index.js doctor --project D:\gitdata\inventory-core --pretty
```

后续可通过 DSH Web 右侧栏 **Native Engineer** 面板或 CLI 发起需求：

```powershell
# 示例：创建第一个需求（如项目脚手架与鉴权/基础模块）
node D:\gitdata\native-engineer\plugins\native-engineer\dist\cli\index.js create REQ-1 --title "项目脚手架与双数据库基础层" --profile standard --project D:\gitdata\inventory-core
```

> 提示：待首个编码需求建立 `package.json` 及测试/构建脚本后，请同步更新 `.native-engineer/config.json` 中的 `commands`（`unit` / `build` / `test`）以启用自动化证据封存。
