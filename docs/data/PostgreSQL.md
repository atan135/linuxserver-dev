# PostgreSQL

更新时间：2026-07-31

PostgreSQL 是当前 MyServer 生产部署的权威持久化数据库。本仓库只维护
基础设施、运维契约和验证步骤；应用镜像、迁移 SQL 与 `db:deploy` 实现在
`atan135/myserver.git` 的受控 release bundle 中。

## 已验证的现网事实

2026-07-31 11:16:08 +08:00 的只读快照确认：

- PostgreSQL 版本为 `16.6`，数据位于 Docker 命名卷
  `myserver_postgres-data`，容器挂载点为 `/var/lib/postgresql/data`。
- 存在控制库 `myserver_control`，以及 `myserver_auth`、`myserver_game`、
  `myserver_chat`、`myserver_announce`、`myserver_mail` 五个业务库。
- `5432/tcp` 仅在 Docker internal 网络可达，未发布到主机。
- Compose 配置校验成功，PostgreSQL 容器健康。

详见 [生产运行态快照](../ops/docker-snapshots/2026-07-31T111608+0800/runtime-inventory.md)。

已采集到唯一非内置角色 `myserver` 具有超级用户、建角色、建库和复制权限，且
拥有控制库、五个业务库及 `postgres` 数据库。应用环境变量未读取，因此不能证明
每个应用容器的实际登录身份；迁移历史、备份工件和恢复演练记录仍未采集。

## 身份与受保护配置

bootstrap、migration 与应用运行身份必须分离。应用身份不得拥有不需要的
DDL 权限。每个业务库的迁移凭据只能从受保护的 `MIGRATION_ENV_FILE` 注入，
并使用下列命名契约：

```text
MYSERVER_DB_MIGRATION_<DATABASE>_URL
MYSERVER_DB_MIGRATION_<DATABASE>_USER
MYSERVER_DB_MIGRATION_<DATABASE>_PASSWORD
```

`<DATABASE>` 的实际值、应用连接变量名称和权限由 release bundle 的受控模板
复核。不要把 DSN、密码、token、私钥或 `.env` 文件内容写进 Git、命令行、
日志或 JSON 报告。

当前只验证了 `/data/myserver/secrets` 目录为 `0700`、其中环境文件为 `0600`
且归 `gameops` 所有；未读取文件内容。

现网 `myserver` 的权限不符合上述最小权限目标。不要在运行中的数据库直接执行
`REVOKE`、`ALTER OWNER` 或删除角色；必须先具备受控 backup artifact、隔离
恢复演练、应用兼容性评估和经审批的角色拆分 migration。

## 初始建库与角色准备

只在新建、经批准的 PostgreSQL 数据卷上执行 bootstrap。它可以创建控制库、
五个业务库和最小权限角色，但不得创建业务表、索引或填充数据。

对现有 `myserver_postgres-data` 卷：

- 不删除卷，不重跑容器初始化来取得“干净”状态。
- 不用应用连接身份执行 DDL。
- 先复核 release record 中的库、角色、授权与迁移兼容性，再进入迁移门禁。

## 受控迁移

生产迁移只能使用 MyServer release bundle 的编排入口，不得直接执行 SQLx CLI、
手工 SQL 或一键容器初始化脚本：

```bash
npm run db:deploy -- preflight --environment production
npm run db:deploy -- apply --environment production --actor release-operator
npm run db:deploy -- postflight --environment production --check-readiness --require-readiness
```

顺序是：锁定 release 输入和备份证据，核验依赖健康，执行 `preflight`，经
审批执行 `apply`，启动目标应用版本，最后执行 `postflight` 并保存 readiness
结果。任一步失败均停止发布并按已批准的回滚边界处理。

`apply` 和 `postflight` 没有从本次快照获得成功执行证据，不能在检查清单中
标为完成。

## 连接与巡检

连接巡检应在 internal 网络或 PostgreSQL 容器内执行，且使用受保护凭据来源。
不要发布或临时暴露 `5432/tcp`。以下只读检查示例不打印连接串：

```bash
docker compose ps postgres
docker compose exec postgres pg_isready
docker compose exec postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c '\\l'
docker compose exec postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c 'select now();'
```

执行前由 release operator 在受保护会话中提供环境变量；终端记录和工单中只
保留脱敏结果。需要额外的 `psql` 查询时，先确认其不会返回用户数据、schema
内容或敏感设置。

## 容量、备份与恢复

当前未验证保留周期、可用容量、WAL 增长、连接上限、RPO/RTO、备份 artifact
或恢复演练。下一次发布 record 必须记录这些数据和复核日期。

2026-07-31 12:03 的只读复核补充了当前基线：`/data` 可用 `56G`，数据卷占用
`104M`，`max_connections=50`，`shared_buffers=512MB`，`wal_level=replica`，
`max_wal_size=1GB`，`archive_mode=off`。备份目录的 artifact 数量为 `0`。这些
值不代表已批准的容量/保留目标，也不能证明 WAL 归档或按时间点恢复可用；详见
[12:03 只读复核](../ops/docker-snapshots/2026-07-31T120309+0800/read-only-verification.md)。

2026-07-31 12:44 的补充只读核查确认 PostgreSQL 的
`pg_stat_archiver.archived_count=0`，`/data/myserver/backups` 仍无文件和总字节数，
且未获得 checksum、artifact ID、逻辑 dump、Restic snapshot 或恢复演练证据。
主机也未在 `gameops` 可执行路径中发现 Restic。这只能说明本机可观察状态，不能
排除异机或外部托管备份；阶段 5 的所有验收项仍必须以受控备份与隔离恢复的实际
记录为准。详见[备份恢复只读核查](../ops/docker-snapshots/2026-07-31T124411+0800/backup-recovery-readonly-verification.md)。

备份应至少包含五个业务库、控制库、角色/权限元数据和校验和。不可逆迁移前，
为每个受影响库关联 backup artifact ID 与 checksum；随后由 Restic 保存至异机
位置。详细流程见 [Restic](../ops/Restic.md)。

恢复必须在隔离环境演练：初始化新主机和受控角色，恢复单库或全部库，核验
migration history，运行应用 readiness，并进行数据抽样。没有演练记录时，
恢复能力保持未完成。

## 观察重点

- 可用性、连接数、锁等待、事务、慢查询。
- WAL、数据卷与备份新鲜度。
- 容器健康、重启次数和 internal 网络边界。
- migration 三阶段结果、服务注册与业务 readiness。

Prometheus/Grafana 的实际 PostgreSQL 指标采集和告警尚未从运行快照中验证。
