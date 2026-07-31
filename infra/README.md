# infra（历史 MariaDB 模板）

本目录保留早期单机 MariaDB 基础设施模板，仅用于历史追溯。它不是当前生产
部署来源，禁止用其中的 `compose.yaml`、`.env.example`、路径或启动命令创建、
覆盖或变更现网服务。

当前生产事实和操作入口：

- 活动部署使用 MyServer 的版本化 release Compose；运行事实见
  [Docker 生产快照](../docs/ops/docker-snapshots/2026-07-31T111608+0800/README.md)。
- 下一次发布、PostgreSQL、受保护配置和迁移门禁遵循
  [生产部署契约](../docs/deploy/生产部署契约.md)。
- PostgreSQL 初始化、迁移、备份和恢复规范见
  [PostgreSQL](../docs/data/PostgreSQL.md)。

如需创建新的可执行基础设施模板，必须以已批准的 MyServer release bundle 为
来源，固定镜像 digest，使用 PostgreSQL，并在隔离环境完成 Compose 校验和恢复
验证后再纳入本仓库。不得通过修改本历史模板推断或替代生产部署。
