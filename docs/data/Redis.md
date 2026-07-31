# Redis

更新时间：2026-07-31

Redis 是本项目的缓存和短期状态组件。它不替代 PostgreSQL 的权威持久化，也不替代 NATS 的服务间事件总线。

## 已验证现网边界

Redis 容器位于 `myserver_internal`，容器端口 `6379/tcp` 未发布到主机。13:55 的
只读巡检确认 Redis 需要认证；为避免读取凭据，本次没有把 AOF、RDB、内存上限或
淘汰策略标为已验证的运行事实。

MyServer 正式 release 文档要求 Redis 使用 AOF `everysec`、`save ""` 禁用默认
RDB snapshot，并采用 `noeviction`。该要求服务于 session、ticket、route、registry
和 worker lease；不得把正式 release 改为纯缓存或 `allkeys-lru`，除非应用发布
负责人同步评审故障语义、容量和恢复路径。

## 用途

- 登录 session、ticket、短期 token。
- 热点配置和缓存。
- 限流计数。
- 在线状态的短期索引。
- 排行榜和临时积分榜。
- 服务注册、短期协调和简单分布式锁。

## 不适合承载

- 账号、资产、订单等权威数据。
- 需要复杂事务和长期审计的数据。
- 大规模可靠消息流；这类需求由 NATS JetStream 或数据库任务表承担。

## 部署方式

生产 Compose 由 MyServer release bundle 提供，不公网开放 `6379/tcp`。下例仅说明
必要边界，不得替代活动 release 的版本化 Compose：

```yaml
services:
  redis:
    image: redis:7
    restart: unless-stopped
    command:
      - redis-server
      - /usr/local/etc/redis/redis.conf
    volumes:
      - ./redis/redis.conf:/usr/local/etc/redis/redis.conf:ro
      - redis-data:/data
    networks:
      - internal
    ulimits:
      nofile:
        soft: 524288
        hard: 524288

volumes:
  redis-data:
```

基础 `redis.conf` 示例：

```conf
bind 0.0.0.0
protected-mode yes
port 6379
dir /data
appendonly yes
appendfsync everysec
maxmemory-policy noeviction
save ""
```

`maxmemory` 数值由 release record 的容量预算确定，不能沿用示例值。AOF 和 Redis
数据卷是否纳入恢复范围，应按发布版本的业务状态语义明确记录。

## 基础使用

Redis 已启用认证。巡检只能由受控运维会话以受保护的 `REDISCLI_AUTH` 或等效
secret 注入方式执行；不要把 `-a` 参数、连接 URI 或结果中的业务 key 写入 shell
历史、工单或 Git。只保留脱敏的 `PING`、内存、持久化、慢日志和连接数结论。

## 备份

正式 release 将 Redis 用作 session、ticket、route、registry 和 worker lease 的
运行时存储，并要求 AOF。备份与恢复策略必须覆盖 Docker 管理的数据卷及 AOF，
并明确 session/ticket 失效、registry 重建和 route 一致性；Redis 恢复不能替代
PostgreSQL 恢复。

## 巡检重点

- `used_memory` 与 `maxmemory`。
- `evicted_keys` 是否持续增长。
- `blocked_clients`。
- `slowlog`。
- key 过期策略是否符合业务预期。
- `6379/tcp` 是否没有公网暴露。

## 参考资料

- Redis 官方镜像：https://hub.docker.com/_/redis
