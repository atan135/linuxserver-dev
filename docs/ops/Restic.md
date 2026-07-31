# Restic

更新时间：2026-07-31

Restic 是本项目推荐的加密备份工具，用于把 PostgreSQL 备份、配置、部署脚本和关键状态同步到异机或对象存储。

## 已验证的现网状态

2026-07-31 12:44 的目标主机只读核查未在 `gameops` 可执行路径中发现 Restic
二进制，也未观察到名称匹配 Restic 的 Docker 镜像、容器或 `gameops` user
systemd timer/unit。`/data/myserver/backups` 当时无文件，PostgreSQL
`archive_mode=off` 且归档计数为 `0`。system 级唯一名称匹配的
`dpkg-db-backup.timer` 是系统包数据库维护，不构成 MyServer 备份证据。

这不是异机、外部托管或未按名称匹配的备份不存在的结论；为避免暴露敏感内容，
本次没有读取 cron/systemd 任务正文、Restic repository/password、环境文件或
备份内容。没有 artifact、checksum、Restic snapshot 与隔离恢复演练记录前，
不得将备份或恢复能力标为完成。详情见
[备份恢复只读核查](docker-snapshots/2026-07-31T124411+0800/backup-recovery-readonly-verification.md)。

## 用途

- 加密备份。
- 去重存储。
- 支持快照和按快照恢复。
- 支持本地、SFTP、S3 兼容对象存储等后端。

## 本项目备份范围

必须备份：

- PostgreSQL 五个业务库、控制库及角色/权限元数据的受控逻辑备份。
- `/data/myserver/release` 中版本化的 release 配置和部署脚本。
- secret 文件清单和受控密钥管理位置；不将生产 secret 值复制到常规备份命令或 Git。
- Caddy 配置。
- Grafana dashboard/provisioning。

按使用情况备份：

- Docker 管理的 Redis 数据卷：Redis 承载需保留业务状态时备份。
- Docker 管理的 NATS 数据卷：启用 JetStream 时备份。
- `/data/loki`：日志是否备份按成本和留存要求决定。
- `/data/prometheus`：指标通常可不做长期备份，重要面板和告警规则必须备份。

## 安装方式

Ubuntu 可先使用 apt 安装：

```bash
sudo apt update
sudo apt install -y restic
restic version
```

如 apt 版本过旧，再改用 restic 官方二进制，并记录安装版本。

## 初始化仓库

示例使用 SFTP 远端，实际地址替换为你的备份服务器：

```bash
export RESTIC_REPOSITORY=sftp:backup-user@backup.example.com:/srv/restic/myserver
export RESTIC_PASSWORD_FILE=/data/myserver/secrets/restic_password

restic init
```

如果使用 S3 兼容对象存储，需要另外配置访问密钥。密钥不写入 Git。

## 备份示例

生产备份必须由受控的 release/backup 操作入口提供 PostgreSQL 身份，命令行、
日志和 Git 均不出现 DSN、密码或 token。以下模板说明顺序，执行前替换由运行
手册批准的数据库列表和目标路径：

```bash
backup_time=$(date -u +%Y%m%dT%H%M%SZ)
backup_dir=/data/myserver/backups/postgres/$backup_time
mkdir -p "$backup_dir"

# 为 myserver_control 和五个业务库分别生成 custom-format dump。
docker compose exec -T postgres pg_dump -U "$POSTGRES_USER" -Fc -d myserver_auth \
  > "$backup_dir/myserver_auth.dump"

# 单独保存角色和权限元数据；不将文件内容打印到终端。
docker compose exec -T postgres pg_dumpall -U "$POSTGRES_USER" --globals-only \
  > "$backup_dir/globals.sql"

sha256sum "$backup_dir"/* > "$backup_dir/SHA256SUMS"
restic backup "$backup_dir" /data/myserver/release
```

对不可逆 migration，preflight 必须引用每个受影响库的 backup artifact ID 与
checksum。上述命令只是模板，不能代替 `db:deploy` 的备份证据检查或恢复演练。

为避免泄漏，`/data/myserver/secrets` 中的文件内容不进入常规备份命令；恢复时
由受控 secret 管理路径重新提供。Restic 密码需要离线留存。

## 查看与恢复

```bash
restic snapshots
restic check
restic restore latest --target /tmp/restore-test
```

恢复演练要求：

- 能在新机器上恢复部署配置。
- 在隔离的新主机或隔离 Docker 环境初始化受控 PostgreSQL 和角色。
- 先恢复 `globals.sql`，再按库使用 `pg_restore` 恢复；不得覆盖仍在运行的生产库。
- 核验 migration history、服务 readiness 与经批准的数据抽样结果。
- 能验证 Redis/NATS 是否按预期恢复或自动重建。
- 至少每月演练一次。

## 保留策略

早期建议：

```bash
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
```

正式策略需要按业务数据价值、磁盘成本和事故恢复目标调整。

## 巡检重点

- 最近一次备份是否成功。
- `restic check` 是否通过。
- 远端仓库容量是否足够。
- Restic 密码是否离线保管。
- 是否做过可恢复验证，而不只是有备份文件。

## 参考资料

- Restic 官方文档：https://restic.readthedocs.io/
- Restic 安装文档：https://restic.readthedocs.io/en/stable/020_installation.html
