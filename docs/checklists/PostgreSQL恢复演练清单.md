# PostgreSQL 恢复演练清单

恢复演练必须在隔离环境执行，禁止以生产卷、运行中的数据库或未批准的 snapshot
作为演练目标。此清单的完成需要 artifact、checksum、耗时和验证结果。

## 演练记录

- 演练时间：
- 演练负责人：
- 目标环境：
- 恢复点 / artifact ID：
- checksum：
- 开始时间：
- 结束时间：

## 准备

- [ ] 已确认隔离环境不会访问生产 PostgreSQL 卷或 secret。
- [ ] 已从 Restic 恢复经校验的数据库 dump、角色/权限元数据和 release 配置。
- [ ] 已记录 `myserver_control` 与五个业务库的恢复范围。
- [ ] 已按受控角色边界初始化 PostgreSQL；未通过 bootstrap 重置任何既有数据。

## 恢复与验证

- [ ] 已先恢复 `globals.sql`，再逐库执行受控 `pg_restore`。
- [ ] 已核验每个库的 migration history、对象数量和经批准的数据抽样。
- [ ] 已使用对应 release bundle 启动应用，并保存 PostgreSQL、Redis、NATS 健康结果。
- [ ] 已执行应用 readiness，确认无不应出现的 migration 或权限错误。
- [ ] 已验证关键业务只连接隔离环境，且 `5432/tcp` 未暴露到主机公网。

## 结论

- [ ] 已记录实际 RTO、与目标 RTO 的差异和改进项。
- [ ] 已记录无法恢复、校验失败、权限差异或数据完整性风险。
- [ ] artifact、日志和演练报告已脱敏归档；未归档 secret 值或用户数据。

恢复与备份策略见 [PostgreSQL](../data/PostgreSQL.md) 和 [Restic](../ops/Restic.md)。
