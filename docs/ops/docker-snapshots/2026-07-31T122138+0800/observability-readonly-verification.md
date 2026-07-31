# 监控与 Caddy 只读核查

## 核查范围和方法

目标主机：生产 `gameops` SSH 会话。所有远端操作均为只读查询：

- 以 Docker `inspect` 的选择性模板读取状态、网络、端口、挂载和 healthcheck
  是否配置；未展开环境变量、命令参数、标签或挂载源路径。
- 以 `docker stats --no-stream` 采集单个瞬时资源样本，并以 `docker top` 的
  `pid,user,comm` 字段确认进程名；未读取完整命令行。
- 在 `metrics-collector` 中只汇总 `/proc/net` 的监听和既有连接数量；一次
  Node TCP 连通性探针只报告 Redis/NATS 的可达性；一次 HTTP GET 只报告状态
  或不可达，不读取响应体。
- 对 Caddy autosave 只统计指定 JSON 特征的出现次数，不输出主机名、路径、
  上游、认证配置或任何配置值。
- 以容器名、systemd 单元名、进程名和常用监听端口四个只读维度盘点本机
  Prometheus、Loki、Grafana、Alloy 和 exporter。

没有执行迁移、备份、恢复、重启、启动/停止、配置写入、数据库命令或日志读取。

## `metrics-collector`

采集时容器处于 `running` 状态，重启计数为 `0`，镜像默认用户为 `node`，仅加入
`myserver_internal` 网络；没有声明端口、主机发布端口、挂载或 Docker
healthcheck。瞬时资源样本为 CPU `0.00%`、内存 `37.34 MiB / 128 MiB`
（`29.17%`）、网络累计 I/O `127 MB / 175 MB`、`11` 个进程；主进程名为
`node`。

`redis` 和 `nats` 当时均在运行，分别仅声明 internal 的 `6379/tcp` 和
`4222/tcp`（NATS 另声明集群与监控端口），均没有主机发布端口。从
`metrics-collector` 的网络命名空间执行的无凭据 TCP 探针显示 Redis `6379`
和 NATS `4222` 可达；既有连接汇总分别为 `1` 条和 `1` 条。

容器网络命名空间只观察到 Docker 内嵌 DNS stub 的一个 TCP 监听，非 DNS TCP
监听数为 `0`。对该 DNS stub 端口的 `/metrics` 无响应体 GET 不可达，因此没有
观察到 `metrics-collector` 自身 HTTP 指标端点。

以上事实证明采集器运行时具备到两个依赖的网络连通性，并在采集时维持各一条
既有 TCP 连接；不能证明 NATS subscription 已建立或正在消费、Redis 写入成功、
服务指标已暴露、数据库迁移指标存在，或指标内容不含敏感连接信息。前次快照中
已确认相关环境变量键存在，但本次和前次都未读取其值。

## Caddy HTTP(S) 与管理入口

采集时 Caddy 容器处于 `running` 状态，重启计数为 `0`，同时加入
`myserver_edge` 和 `myserver_internal`；发布 `80/tcp`、`443/tcp`，仅容器内声明
`443/udp`、`2019/tcp`，并使用 `/data`、`/config` 两个可写 Docker volume。它没有
Docker healthcheck。主机 `80/tcp`、`443/tcp` 均处于监听状态；对本机根路径的
无响应体 HTTP GET 返回 `308`，证明 HTTP listener 可响应，但不证明特定域名、
HTTPS、上游路由或后台功能可用。

可读的 Caddy autosave 聚合计数为：`reverse_proxy` handler `2`，
`authentication` handler `0`，`http_basic` 标记 `0`，`remote_ip` matcher `0`，
`client_ip` matcher `0`。这不是“管理入口无访问控制”的结论：Caddy JSON 的
结构特征不能覆盖 VPN、云 WAF、外部身份代理、网络 ACL 或其他路由外控制。它也
没有提供后台入口已经受保护的正向证据。

因此阶段 4 的“Caddy 管理入口具备访问控制”仍未验收。要完成该项，需在获批的
受控验证中确认实际后台入口、适用控制层、未授权拒绝与授权访问结果，同时不得
在命令输出或文档记录域名、账号、token、cookie 或认证值。

## Prometheus、Loki、Grafana、Alloy 与告警

本机只读盘点结果如下：

| 观察维度 | Prometheus / Loki / Grafana / Alloy / exporter 结果 |
| --- | --- |
| `docker ps -a` 名称筛选 | 未匹配容器（包括已停止容器） |
| systemd service 单元筛选 | 未匹配单元 |
| 主机进程名筛选 | 未匹配进程 |
| 常用端口监听 | `3000`、`3100`、`9090`、`9100`、`9187`、`9115`、`12345` 均未观察到监听 |

这说明目标主机本地没有获得上述组件实际运行的证据，且没有获得 scrape target、
Loki 写入、Grafana 数据源/面板、Alloy 采集、告警规则、告警投递或故障可见性
的运行证据。该结果不排除外部托管观测平台、其他主机或云侧采集，因此不能据此
断言整套观测系统不存在。

## Checklist 结论

- 阶段 6 的 `metrics-collector` NATS 到 Redis 消费、服务指标和数据库迁移指标
  消费项保持未勾选：仅网络连通性和既有 TCP 连接得到证实。
- 阶段 4 的 Caddy 管理入口访问控制项保持未勾选：没有可接受的正向访问控制
  证据。
- 阶段 6 的 Prometheus、Grafana、Loki、Alloy、采集规则、告警规则和告警测试项
  保持未勾选：本机未观察到组件运行或其运行结果。
