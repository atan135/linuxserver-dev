# MariaDB（历史参考，已弃用）

> 当前生产环境使用 PostgreSQL。本文件仅保留旧方案的追溯信息，不能作为部署、
> 迁移、备份、恢复或故障处理的当前操作手册。请使用 [PostgreSQL.md](PostgreSQL.md)。

更新时间：2026-05-21

MariaDB 是本项目的主业务数据库，负责保存权威持久化数据。当前源码已经使用 MySQL/MariaDB 生态，继续使用 MariaDB 可以降低迁移成本。

## 用途

- 账号、角色、资产、背包、邮件、订单、运营后台等权威数据。
- 需要事务、唯一约束、索引、审计和可恢复性的业务数据。
- 结算后写入的战斗结果、奖励、排行榜持久化快照等。

## 不适合承载

- 高频战斗 tick。
- 玩家实时输入。
- 房间内每帧状态。
- 临时 session 或短期缓存。

这些应留在内存、Redis 或服务内部状态中，结算后再写 MariaDB。

## 部署方式

推荐 Docker Compose 部署，不公网开放 `3306/tcp`：

```yaml
services:
  mariadb:
    image: mariadb:11.4
    restart: unless-stopped
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --innodb-buffer-pool-size=2G
      - --max-connections=300
    environment:
      MARIADB_DATABASE: myserver
      MARIADB_USER: myserver
      MARIADB_PASSWORD_FILE: /run/secrets/mariadb_app_password
      MARIADB_ROOT_PASSWORD_FILE: /run/secrets/mariadb_root_password
    volumes:
      - /data/mariadb/data:/var/lib/mysql
      - ./mariadb/init:/docker-entrypoint-initdb.d:ro
    secrets:
      - mariadb_app_password
      - mariadb_root_password
    networks:
      - internal
    ulimits:
      nofile:
        soft: 524288
        hard: 524288

secrets:
  mariadb_app_password:
    file: /data/secrets/mariadb_app_password
  mariadb_root_password:
    file: /data/secrets/mariadb_root_password
```

初始化脚本可放在：

```text
/data/app/infra/mariadb/init/
```

首次启动后，`MARIADB_DATABASE`、`MARIADB_USER`、密码等初始化变量不会覆盖已有数据目录。修改用户和权限应走 SQL 迁移。

## 基础使用

进入数据库：

```bash
docker compose exec mariadb mariadb -u myserver -p myserver
```

查看状态：

```sql
SHOW DATABASES;
SHOW PROCESSLIST;
SHOW VARIABLES LIKE 'max_connections';
SHOW ENGINE INNODB STATUS\G
```

健康检查：

```bash
docker compose exec mariadb sh -lc 'mariadb-admin ping -u root --password="$(cat /run/secrets/mariadb_root_password)"'
```

## 备份

开发服和早期小规模服可先用 `mysqldump`：

```bash
mkdir -p /data/backups/mariadb
docker compose exec -T mariadb sh -lc 'mariadb-dump -u root --password="$(cat /run/secrets/mariadb_root_password)" --single-transaction --routines --triggers --events myserver' \
  > /data/backups/mariadb/myserver-$(date +%F-%H%M%S).sql
```

正式服建议评估 `mariabackup`，并配合 binlog 做按时间点恢复。备份文件必须通过 Restic 同步到异机或对象存储。

## 恢复

恢复前先在新库或临时容器验证：

```bash
docker compose exec -T mariadb sh -lc 'mariadb -u root --password="$(cat /run/secrets/mariadb_root_password)" myserver' \
  < /data/backups/mariadb/<backup>.sql
```

恢复演练至少每月做一次，并记录恢复耗时和缺失步骤。

## 巡检重点

- 连接数、慢查询、锁等待。
- InnoDB Buffer Pool 命中率。
- `/data/mariadb` 磁盘空间。
- binlog 和备份占用。
- 业务 SQL 是否出现全表扫描。
- 数据库端口是否没有公网暴露。

## 参考资料

- MariaDB Docker 环境变量文档：https://mariadb.com/docs/server/server-management/automated-mariadb-deployment-and-administration/docker-and-mariadb/mariadb-server-docker-official-image-environment-variables
- MariaDB 官方镜像：https://hub.docker.com/_/mariadb
