# Docker Production State Snapshot

Collection time: `2026-07-31T03:16:08Z` (`2026-07-31 11:16:08 +08:00`)

This is a read-only, sanitized production-state snapshot collected over SSH as
`gameops`. It records the current deployment contract for documentation
alignment. It is not a restore bundle, a deployment input, or proof that a
release, migration, backup, recovery, or readiness test has completed.

The detailed findings are in [runtime-inventory.md](runtime-inventory.md).

## Scope and safety controls

- No container was started, stopped, restarted, or changed. No migration,
  backup, restore, readiness test, or database write was executed.
- The collection did not read `.env` files, secret-file contents, container
  environment variables, private keys, database/Redis/NATS URLs, or HTTP
  authentication headers.
- Secret-file evidence is metadata only: directory path, filename, mode,
  owner/group, and byte count.
- Database evidence consists only of PostgreSQL version plus database and role
  names. It contains neither credentials nor connection strings.
- Image references are represented by immutable image IDs; registry locations
  are intentionally omitted from this snapshot.

## Collection commands and outcomes

| Purpose | Read-only command family | Outcome |
| --- | --- | --- |
| Host and Docker | `date`, `/etc/os-release`, `docker version`, `docker compose version`, `docker info` | Succeeded |
| Active deployment | `docker compose ls`, `readlink`, allowlisted `RELEASE` keys, `docker compose config --quiet` | Succeeded; Compose validation returned success |
| Runtime topology | `docker ps`, selected `docker inspect` templates, `docker network inspect`, `docker volume inspect`, `ss -lntup` | Succeeded; no full inspect or environment output was requested |
| PostgreSQL metadata | `postgres --version` and read-only `psql` `SHOW`/catalog queries inside the running PostgreSQL container | Succeeded |
| Secret metadata | `stat` and `find` restricted to file metadata in `/data/myserver/secrets` | Succeeded; contents were not opened |
| Release/migration evidence | allowlisted `grep` lines from `/data/myserver/apply-release.sh`; Compose service names | Succeeded; static workflow evidence only |
| Backup/recovery evidence | directory metadata and filename-only listing under `/data/myserver/backups` | Directory exists; no backup or recovery record was observed |
| Host firewall | `sudo -n ufw status` and `sudo -n ufw status verbose` | Succeeded |
| Cloud security group | No cloud-provider credentials or host-accessible management interface was available | Not verified |

## Difference from the 10:38 snapshot

Compared with [2026-07-31T103852+0800](../2026-07-31T103852+0800/README.md),
the following deployment facts are unchanged at the later collection time:

- Ubuntu `24.04.4 LTS`, Docker Engine `29.6.2`, Docker Compose `v5.3.1`,
  Docker data-root `/data/myserver/docker`, and `local` logging driver.
- Compose project `myserver`, release `v0.1.0-a17391c3da59`, revision
  `a17391c3da5949eef3c9e81577ea804a1c549c33`, and 13 running containers.
- Bridge topology (`myserver_edge` and internal-only `myserver_internal`),
  named volumes, and published service ports (`80/tcp`, `443/tcp`, and
  `4000/udp`). PostgreSQL remains internal-only on `5432/tcp`.
- The PostgreSQL image ID remains
  `sha256:589f3b24f30e60a2b33f79543ed51c8f897589bcde5c59f4dc0e814551eeeb0f`.

Newly observed metadata is recorded in the inventory, including PostgreSQL
`16.6`, health-check coverage, UFW default policy, and the current secret-file
manifest. The only manifest-level change from the earlier snapshot is two
protected `admin-api.env` backup-named files; this observation does not reveal
their content or establish why or when they were created.

## Explicitly unverified conclusions

- Cloud security-group rules cannot be determined from this host session.
- No successful migration execution record was collected. The available
  release script shows the intended runner workflow but is not execution
  evidence.
- No service-level DNS query or end-to-end readiness probe was run. Docker
  network membership, Compose service declarations, and configured container
  health status are narrower forms of evidence.
- `/data/myserver/backups` exists, but no backup artifact, restore record, or
  recovery exercise result was observed. Directory existence is not backup or
  recoverability proof.

## Exclusions

This snapshot contains no Docker volume data, PostgreSQL data, Redis/NATS data,
Caddy certificates, image layers, secret values, or cloud credentials. Use the
controlled deployment process and approved secret-management path for any
future restore or release.
