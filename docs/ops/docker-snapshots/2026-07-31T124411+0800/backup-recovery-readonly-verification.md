# 备份、恢复与回滚只读核查

证据时间：`2026-07-31 12:44:11 +08:00`。结论只代表采集时目标主机的
本地可观察状态；所有远程命令均由 `gameops` SSH 会话以只读方式执行。

## 核查范围与限制

- 只读取备份目录元数据和聚合数量、Restic 二进制版本可用性、Docker 容器/镜像
  名称状态、systemd 单元名称和状态、cron 目录文件数量，以及 PostgreSQL
  `archive_mode` 和 `pg_stat_archiver` 聚合计数。
- 未读取 `.env`、secret、Restic repository/password、数据库连接串、私钥、
  cron 或 systemd unit 正文、备份文件内容或应用日志。
- 未执行 `restic` 的 backup/check/forget/prune/restore 操作，未执行
  `pg_dump`、`pg_restore`、迁移、数据库写操作、容器启停或任何文件写入。

## 本地备份工件与 PostgreSQL 归档

| 项目 | 观察值 |
| --- | --- |
| `/data/myserver/backups` | 存在，目录权限 `0755`，owner/group 为 `root:root` |
| 备份文件数 / 总字节数 | `0` / `0` |
| 备份目录数 | `1`（目录自身） |
| PostgreSQL `archive_mode` | `off` |
| PostgreSQL `pg_stat_archiver.archived_count` | `0` |

因此，本机没有可供复核的 PostgreSQL 逻辑备份 artifact、checksum 或 artifact ID，
也没有 WAL 归档或时间点恢复证据。`archive_mode=off` 不说明数据库异常，但不满足
以归档 WAL 支持 PITR 的前提。

## Restic 与调度观察

- 在 `gameops` 可执行路径中未找到 Restic 二进制；未执行需要 repository 或密码的
  Restic 子命令。
- Docker 中没有名称匹配 `restic`/`backup` 的容器，也未列出名称匹配 Restic 的本地
  镜像；唯一匹配数据库名称的运行容器是 PostgreSQL。
- 活动 release 目录中，按文件名匹配 `restic`、`backup`、`pg_dump` 或 `pgdump` 的
  普通文件数量为 `0`。这只是不读取文件内容的命名筛选，不能排除其他名称的受控
  脚本、外部编排或异机备份。
- system 级 timer 和 unit 文件中唯一名称匹配项为已启用的
  `dpkg-db-backup.timer`/`dpkg-db-backup.service`。其名称表示系统包数据库维护，
  不是 MyServer PostgreSQL 或 Restic 备份的验收证据。
- `gameops` 的 user systemd manager 当时处于 `running`，其 timer/unit 文件中未匹配
  Restic、backup、PostgreSQL 或 pg_dump 名称。
- `/etc/cron.d`、`cron.hourly`、`cron.daily`、`cron.weekly`、`cron.monthly` 分别有
  `3`、`1`、`7`、`2`、`1` 个普通文件。为避免输出可能含凭据的任务正文，未读取
  cron 文件或用户 crontab；这些数量不证明存在或不存在生产备份调度。

上述结果不能排除另一主机、外部托管服务、云侧策略或未按名称匹配的自动化；但目标
主机没有提供可审计的本地 Restic、备份 artifact、checksum、恢复点或恢复演练证据。

## Checklist 结论

- 阶段 5 的 PostgreSQL 逻辑备份、Restic 异机保存、不可逆 migration 的 artifact
  ID/checksum、恢复步骤验收、隔离五库恢复演练和回滚边界均保持未勾选。
- 继续推进前需经审批建立受保护的备份运行入口、生成并保留脱敏 artifact 记录，
  然后在隔离环境完成恢复演练。不得以本次空目录或工具缺失查询替代执行证据。
