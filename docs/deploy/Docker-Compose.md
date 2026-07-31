# Docker Compose

更新时间：2026-07-31

Docker Compose 是当前生产发布的编排工具。唯一的生产部署来源是 MyServer
release bundle 中版本化的 `compose.production.yml` 与受保护的 env-file 引用；
本仓库不复制应用镜像构建、业务源码或迁移 SQL。

## 已验证拓扑

- Compose 项目为 `myserver`，11:16 时运行 13 个容器。
- `myserver_edge` 是公网 bridge 网络；`myserver_internal` 是 internal bridge
  网络。
- Caddy 发布 `80/tcp`、`443/tcp`；`game-proxy` 发布 `4000/udp`。
- PostgreSQL、Redis、NATS 仅 internal 可达；PostgreSQL `5432/tcp` 不发布主机。
- `game-proxy`、`game-server`、`match-service` 共享 `game-sockets` 卷。

具体容器、卷和端口见 [运行态快照](../ops/docker-snapshots/2026-07-31T111608+0800/runtime-inventory.md)。

## 配置与发布

发布前必须锁定干净来源 commit、release bundle、镜像 digest、Compose/env-file
引用、迁移兼容性和备份/恢复证据。不得将 secret 值、完整 DSN 或本机 `.env`
文件放入 Git。

在目标 release 目录执行静态校验，只记录成功/失败与脱敏的 release ID：

```bash
docker compose --env-file compose.production.env -f compose.production.yml config --quiet
```

生产迁移不能用 `docker compose exec` 或直接运行 migration 容器替代。只能使用
release bundle 的受控入口：

```bash
npm run db:deploy -- preflight --environment production
npm run db:deploy -- apply --environment production --actor release-operator
npm run db:deploy -- postflight --environment production --check-readiness --require-readiness
```

完整顺序、责任人和回滚限制见 [生产部署契约](生产部署契约.md)。

## 变更限制

- 不执行 `docker compose down -v`、删除命名卷或以 bootstrap 重置已有数据。
- 不将 PostgreSQL、Redis、NATS 或管理端口新增为主机公开端口。
- TCP fallback、服务发现、local socket、Caddy 后台访问控制必须经实际连通性验证，
  不能只凭 Compose 声明标为通过。

## 参考资料

- Docker Compose 文档：https://docs.docker.com/compose/
- Compose 文件参考：https://docs.docker.com/reference/compose-file/
