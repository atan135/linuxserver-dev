# MariaDB（已弃用历史参考）

MyServer 当前生产架构不使用 MariaDB 或 MySQL。早期 MariaDB Compose、初始化、
dump 和恢复命令已移除，避免它们被误用于 PostgreSQL 五库环境。

当前数据库操作请使用 [PostgreSQL.md](PostgreSQL.md)：

- PostgreSQL `16.6`、一个控制库与五个业务库的已验证部署事实；
- bootstrap、migration 和应用身份分离；
- 仅通过 `npm run db:deploy` 执行受控迁移；
- PostgreSQL 逻辑备份、Restic 和隔离恢复演练要求。

如确需查阅被移除的旧 MariaDB 操作，请通过 Git 历史检索。不得将其作为当前
生产部署、备份、恢复或故障处理步骤。
