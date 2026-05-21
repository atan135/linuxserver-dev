# AGENTS

本文档给 AI 协作者和自动化代理使用。给人阅读的项目入口是 [README.md](README.md)，文档索引是 [docs/README.md](docs/README.md)。

## 仓库职责

本仓库是游戏服务器后台的基础设施与运维文档仓库，不是游戏服务端源码仓库。

应用源码仓库：

- [atan135/myserver.git](https://github.com/atan135/myserver.git)

本仓库重点维护：

- 云服务器配置和安全基线
- Docker Compose 部署方案
- MariaDB、Redis、NATS 等基础组件运维
- 监控、日志、告警、备份和恢复
- 发布、回滚、压测和上线检查清单

## 当前关键决策

- 主机系统：Ubuntu 24.04 LTS
- 管理用户：`gameops`
- SSH 端口：`28451/tcp`
- SSH root 登录：禁用
- SSH 密码登录：初始化阶段暂时保留，生产前再关闭
- 防火墙：UFW 默认拒绝入站
- 主业务数据库：MariaDB
- 部署方式：Docker Compose 为主，不引入 Kubernetes
- 公网游戏入口：`game-proxy`
- `game-proxy` 部署建议：Docker `network_mode: host`
- `game-server` 不直接公网开放，当前由 `game-proxy` 转发

## 文档边界

- 服务器真实状态写入 `docs/ops/`。
- 部署方案写入 `docs/deploy/`。
- 访问控制、安全组、SSH、密钥和凭据策略写入 `docs/security/`。
- MariaDB、Redis、NATS 运维写入 `docs/data/`。
- Prometheus、node_exporter、Grafana、Loki、Grafana Alloy、日志和告警写入 `docs/observability/`。
- 压测与容量规划写入 `docs/capacity/`。
- 可执行检查清单写入 `docs/checklists/`。

应用协议、代码架构、业务模块、接口行为和源码级设计不要长期维护在本仓库，应回到 `atan135/myserver.git`。

## 工作规则

- 不要把计划写成已完成状态。
- 修改“已完成”项前，必须有用户提供的命令输出或本地可验证证据。
- 不提交明文密码、token、私钥、完整数据库连接串或云厂商凭据。
- 不执行破坏性命令，例如删除数据盘、重置 git、清空数据库，除非用户明确要求。
- 不擅自改动 `C:\project\MyServer` 源码，除非用户明确把任务切换到源码仓库。
- 服务器命令默认只给用户执行，除非当前环境明确连接到远程服务器。
- 文档改动优先保持短、准、可执行，避免把临时讨论写成长期规范。

## 当前重要文档

- [docs/ops/服务器配置.md](docs/ops/服务器配置.md)
- [docs/README.md](docs/README.md)

## 后续优先级

1. 安装 Docker Engine 和 Compose。
2. 配置 Docker data-root 到 `/data/docker`。
3. 建立 `/data` 标准目录。
4. 为 `atan135/myserver.git` 补齐生产 Dockerfile、Compose、环境变量模板和 secret 管理。
5. 部署 MariaDB、Redis、NATS。
6. 明确 `game-proxy` 与 `game-server` 的 local socket 共享方式，或改造为容器内网 TCP。
7. 建立监控、日志、备份、恢复和压测清单。
