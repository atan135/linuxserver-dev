# Sanitized Runtime Inventory

Evidence time: `2026-07-31 11:16:08 +08:00`. All values below are the observed
state at collection time, not a desired-state specification.

## Host and deployment

| Item | Observed value |
| --- | --- |
| Operating system | Ubuntu `24.04.4 LTS` |
| Docker Engine | `29.6.2` (API `1.55`) |
| Docker Compose | `v5.3.1` |
| Docker data-root | `/data/myserver/docker` |
| Docker logging driver | `local` |
| Compose project | `myserver`, `running(13)` |
| Compose configuration | `docker compose config --quiet`: success |
| Active release path | `/data/myserver/release/v0.1.0-a17391c3da59` |
| Release ID | `v0.1.0-a17391c3da59` |
| Source revision | `a17391c3da5949eef3c9e81577ea804a1c549c33` |

## Containers and mounts

All containers use restart policy `unless-stopped`. `internal` in the ports
column means the Docker port has no host publication. Image identifiers are
immutable local image IDs, not registry URLs.

| Container | Image ID | Health | Ports | Networks | Mounts |
| --- | --- | --- | --- | --- | --- |
| `myserver-caddy-1` | `sha256:97b7ba380a4d0654e49e68d00e85b189a426b9c933eaf103fe21d502057a8558` | not configured | `80/tcp`, `443/tcp` published; `443/udp`, `2019/tcp` internal | edge, internal | `caddy-config` -> `/config` (rw); `caddy-data` -> `/data` (rw) |
| `myserver-admin-api-1` | `sha256:645d22ba71ef62587641a5a297ec70d3963dca34f1523949f8dd70362f6fe538` | healthy | none | internal | none |
| `myserver-auth-http-1` | `sha256:707918d95d7011669150f035d271ea4e1c8396e712042cdd592ed9cccbe6e39a` | healthy | none | internal | none |
| `myserver-game-proxy-1` | `sha256:e43eeb63f08db9fab2c116251a4491b20d1e378b3341d0fe06be3f0ec82768f8` | not configured | `4000/udp` published | edge, internal | `game-audit` -> `/var/log/myserver` (rw); `game-sockets` -> `/run/myserver` (rw) |
| `myserver-match-service-1` | `sha256:de3bf21f23175d39a2dee1d94a727c1ca29f3391393e571e75f5583911af864e` | not configured | none | internal | `game-sockets` -> `/run/myserver` (rw) |
| `myserver-mail-service-1` | `sha256:f1656b9a7ff7b1d8e7b449fad458303d9eaa9f460aaaf06c56edb49b2e1b52b8` | not configured | none | internal | none |
| `myserver-game-server-1` | `sha256:803bbeef5bdb9da1938a78c171b23d7dd13ba36e97c19fab428ee0b79986cfe1` | not configured | none | internal | `game-sockets` -> `/run/myserver` (rw); `game-audit` -> `/var/log/myserver` (rw); release `csv` and `scene` binds (ro) |
| `myserver-metrics-collector-1` | `sha256:9524fecdaafecb606634072f05be19197ed5f5837da0d6c750ca9eded98c978f` | not configured | none | internal | none |
| `myserver-announce-service-1` | `sha256:829e3cad33dbf02770a47bbf4aa8d22867f7aac485f8ef0dc419157a2cfb5b5c` | not configured | none | internal | none |
| `myserver-chat-server-1` | `sha256:f20522c7a1e8374f9371e3d05b51f2b082ee2dbd000f9a0ccd07ddaf69e28770` | not configured | none | internal | none |
| `myserver-postgres-1` | `sha256:589f3b24f30e60a2b33f79543ed51c8f897589bcde5c59f4dc0e814551eeeb0f` | healthy | `5432/tcp` internal | internal | `postgres-data` -> `/var/lib/postgresql/data` (rw); bootstrap and PostgreSQL config binds (ro) |
| `myserver-redis-1` | `sha256:519f0189dfdee3bc0bad61fb265fe73d864b5c64020e6579ad48a45c49965635` | healthy | `6379/tcp` internal | internal | `redis-data` -> `/data` (rw); Redis config bind (ro) |
| `myserver-nats-1` | `sha256:2b131a763e1c5e7899d4d4203b9a29d75ceb0c1519078856de3881c4a0eaf1d6` | healthy | `4222/tcp`, `6222/tcp`, `8222/tcp` internal | internal | `nats-data` -> `/data` (rw); NATS config bind (ro) |

## Network, data, and host listeners

| Network | Driver | Internal | Subnet | Members |
| --- | --- | --- | --- | --- |
| `myserver_edge` | bridge | no | `172.18.0.0/16` | Caddy, game-proxy |
| `myserver_internal` | bridge | yes | `172.30.0.0/24` | Caddy, PostgreSQL, Redis, NATS, game-proxy, and all application services |

Named local volumes are `myserver_caddy-config`, `myserver_caddy-data`,
`myserver_game-audit`, `myserver_game-sockets`, `myserver_nats-data`,
`myserver_postgres-data`, and `myserver_redis-data`. Their Docker-managed paths
are beneath `/data/myserver/docker/volumes/`.

Observed host listeners relevant to this deployment are `80/tcp`, `443/tcp`,
and `4000/udp` on all interfaces. `28451/tcp` is the administration listener;
`127.0.0.1:8787/tcp` is also listening locally. PostgreSQL `5432/tcp` has no
host publication and is not present in the host listener list.

## PostgreSQL metadata

| Item | Observed value |
| --- | --- |
| Container image ID | `sha256:589f3b24f30e60a2b33f79543ed51c8f897589bcde5c59f4dc0e814551eeeb0f` |
| PostgreSQL executable | `postgres (PostgreSQL) 16.6` |
| `SHOW server_version` | `16.6` |
| Data storage | named volume `myserver_postgres-data` mounted at `/var/lib/postgresql/data` |
| Docker port exposure | `5432/tcp` internal only; no host publication |
| Non-template databases | `myserver_control`, `myserver_auth`, `myserver_game`, `myserver_chat`, `myserver_announce`, `myserver_mail` |
| Application/login role names | `postgres`, `myserver` |
| Built-in PostgreSQL role names observed | `pg_checkpoint`, `pg_create_subscription`, `pg_database_owner`, `pg_execute_server_program`, `pg_monitor`, `pg_read_all_data`, `pg_read_all_settings`, `pg_read_all_stats`, `pg_read_server_files`, `pg_signal_backend`, `pg_stat_scan_tables`, `pg_use_reserved_connections`, `pg_write_all_data`, `pg_write_server_files` |

The database list represents one control database plus five business databases.
No roles, credentials, privileges, DSNs, schema contents, migration history, or
database writes were collected.

## Secrets and firewall

The protected secret directory is `/data/myserver/secrets`, mode `0700`, owner
and group `gameops`. Every listed file is mode `0600`, owner and group
`gameops`; contents were not accessed.

| Filename | Bytes |
| --- | ---: |
| `admin-api.env` | 1235 |
| `admin-api.env.bak.20260730T014349Z` | 1135 |
| `admin-api.env.bak.20260730T014648Z` | 1151 |
| `announce-service.env` | 710 |
| `auth-http.env` | 834 |
| `chat-server.env` | 535 |
| `game-proxy.env` | 743 |
| `game-server.env` | 902 |
| `infrastructure.env` | 291 |
| `mail-service.env` | 993 |
| `match-service.env` | 413 |
| `metrics-collector.env` | 284 |
| `migration.env` | 859 |

UFW is active with `deny (incoming)`, `allow (outgoing)`, and `deny (routed)`
defaults. Its relevant inbound allow rules are `28451/tcp`, `80/tcp`,
`443/tcp`, and `4000/udp` for IPv4 and IPv6. The cloud security-group state is
not verified from this host session.

## Deployment workflow evidence and limits

The Compose service list includes `postgres`, `redis`, `nats`, `game-server`,
`game-proxy`, `auth-http`, `admin-api`, `announce-service`, `caddy`,
`chat-server`, `match-service`, `mail-service`, and `metrics-collector`. The
container-network membership above is evidence of the current Docker service
discovery topology; no DNS lookup was performed.

`/data/myserver/apply-release.sh` contains static workflow steps that wait for
PostgreSQL, Redis, and NATS to become healthy, then invoke a one-shot
`migration-runner` `preflight`, `apply`, and `postflight` with readiness
required. The script comment states that the runner requires backup evidence.
This is intended workflow evidence only: there was no running migration-runner
container and no migration execution record was collected.

`/data/myserver/backups` exists, mode `0755`, owner/group `root`, and no file
record was observed at collection depth. No backup artifact, restoration log,
or recovery exercise record can therefore be claimed from this snapshot.
