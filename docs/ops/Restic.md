# Restic

更新时间：2026-05-21

Restic 是本项目推荐的加密备份工具，用于把 MariaDB 备份、配置、部署脚本和关键状态同步到异机或对象存储。

## 用途

- 加密备份。
- 去重存储。
- 支持快照和按快照恢复。
- 支持本地、SFTP、S3 兼容对象存储等后端。

## 本项目备份范围

必须备份：

- MariaDB 逻辑备份或物理备份。
- `/data/app` 中的部署脚本和 Compose 配置。
- `/data/secrets` 中需要恢复服务的密钥材料，前提是访问权限严格限制。
- Caddy 配置。
- Grafana dashboard/provisioning。

按使用情况备份：

- `/data/redis`：Redis 承载需保留业务状态时备份。
- `/data/nats`：启用 JetStream 时备份。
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
export RESTIC_PASSWORD_FILE=/data/secrets/restic_password

restic init
```

如果使用 S3 兼容对象存储，需要另外配置访问密钥。密钥不写入 Git。

## 备份示例

先生成 MariaDB 备份，再让 Restic 备份文件和配置：

```bash
mkdir -p /data/backups/mariadb
docker compose exec -T mariadb sh -lc 'mariadb-dump -u root --password="$(cat /run/secrets/mariadb_root_password)" --single-transaction --routines --triggers --events myserver' \
  > /data/backups/mariadb/myserver-$(date +%F-%H%M%S).sql

restic backup \
  /data/backups \
  /data/app \
  /data/secrets
```

为避免泄漏，`/data/secrets` 只能由受信备份仓库保存，并且 Restic 密码需要离线留存。

## 查看与恢复

```bash
restic snapshots
restic check
restic restore latest --target /tmp/restore-test
```

恢复演练要求：

- 能在新机器上恢复部署配置。
- 能恢复 MariaDB 并启动业务。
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
