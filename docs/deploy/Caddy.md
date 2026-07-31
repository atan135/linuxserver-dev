# Caddy

更新时间：2026-07-31

Caddy 是当前 MyServer 的容器化 HTTP(S) 边缘入口。生产配置唯一来源是活动
release bundle 的版本化 Compose 与 Caddyfile；本仓库不维护可直接覆盖现网的
裸机安装方案、域名或反向代理路由示例。

## 已验证现网状态

2026-07-31 13:55 的只读复核确认：

| 项目 | 值 |
| --- | --- |
| 容器 | `myserver-caddy-1`，属于 Compose 项目 `myserver` |
| 网络 | 同时连接 `myserver_edge` 与 `myserver_internal` |
| 主机发布 | `80/tcp`、`443/tcp` |
| 版本 | `v2.10.2` |
| 重启策略 / healthcheck | `unless-stopped` / 未配置 Docker healthcheck |
| 配置校验 | `caddy validate --config /etc/caddy/Caddyfile` 通过；文件存在格式化提示 |

游戏 UDP/KCP 不经过 Caddy：`game-proxy` 在 edge bridge 网络发布 `4000/udp`。
Caddy 容器的 `443/udp` 和管理端口仅为内部容器端口，未发布到主机。

证据见 [13:55 只读复核](../ops/docker-snapshots/2026-07-31T135537+0800/live-readonly-verification.md)。

## 发布与巡检边界

- 只通过新的 release bundle 与 `apply-release.sh` 更新 Caddy；不在运行中直接修改
  容器、Caddyfile、证书状态卷或执行手工 reload。
- Caddy 的 `/data`、`/config` 为 Docker 命名卷，保存证书与运行状态。不得套用
  `/data/caddy` bind-mount 模板或删除这些卷。
- 13:55 前的 autosave 观察到两个 `reverse_proxy` handler，但没有形成后台认证、
  IP allowlist、VPN 或零信任控制已生效的证据。管理入口访问控制必须单独验收。
- 发布前后只记录脱敏的 `docker compose ps`、Caddy 校验、证书状态和端到端结果；
  不提交域名、token、私钥、完整路由配置或 Caddy autosave。

在活动 release 目录内可以执行只读校验：

```bash
cd "$(readlink -f /data/myserver/release/current)"
docker compose --env-file ./compose.production.env -f ./compose.production.yml \
  exec caddy caddy validate --config /etc/caddy/Caddyfile
```

该校验不替代证书续期、管理入口授权或 HTTP/WebSocket 的端到端验收。

## 参考资料

- Caddy 安装文档：https://caddyserver.com/docs/install
- Caddy reverse_proxy 文档：https://caddyserver.com/docs/caddyfile/directives/reverse_proxy
