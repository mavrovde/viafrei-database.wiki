# Architecture

viafrei-database is **one image and one long-lived process**. The same binary is also a command-line tool: every step the service runs on its own can be run once by hand (`migrate`, `partitions ensure`, `check`, …).

## The components

```mermaid
flowchart TB
  subgraph svc["viafrei-database container (serve)"]
    direction TB
    boot["Boot sequence"]
    mig["Migrator<br/>baseline + db/migrations via psql"]
    part["Partition keeper<br/>ensure_daily_partitions"]
    roles["Role-password step<br/>db/roles SQL + mounted secrets"]
    state["Readiness state<br/>ledger recheck every VF_DB_RECHECK_S"]
    ready["Readiness port 8080<br/>/healthz and /ready"]
    iface["Interface port 8090<br/>diagnostics + four actions<br/>only when DB_HOST is set"]
    boot --> mig --> part --> roles
    mig --> state
    part --> state
    roles --> state
    state --> ready
    state --> iface
  end
  pg[("PostgreSQL 16 + PostGIS 3.4")]
  secrets[/"Mounted secret files<br/>one per role"/]
  mig -- "psql, owner role" --> pg
  part -- "psql" --> pg
  roles -- "psql, stdin only" --> pg
  secrets --> roles
  iface -- "pg pool, read-only transactions" --> pg
  state -- "pg pool" --> pg
```

| Component | What it does | Source |
|---|---|---|
| Migrator | Applies the baseline on an empty database, then every pending file in `db/migrations`, each recorded in `schema_migrations` | `src/migrations/` |
| Partition keeper | Runs `select ensure_daily_partitions(N);` at boot (N = 30) and again every `VF_DB_PARTITIONS_EVERY_H` hours (24) | `src/partitions.ts` |
| Role-password step | Gives each service role its password from a mounted secret file | `src/roles.ts`, `db/roles/` |
| Readiness port (8080) | `GET /healthz` (200 while the process runs) and `GET /ready` (200 `READY <head>` or 503 `NOT READY: <why>`); plain text with `X-Content-Type-Options: nosniff` and `Cache-Control: no-store` | `src/server/http.ts` |
| Interface port (8090) | Server-rendered diagnostics page, `/api/status.json`, and the four owner actions | `src/server/` |

Two tools talk to the database:

- **`psql`** (version 16, in the image) runs every migration, the partition function and the role step. It is the only faithful way to apply files that use `\gexec` or `create index concurrently`. It is always started with `-v ON_ERROR_STOP=1 -q -X`, and the password goes in `PGPASSWORD`, never on the command line.
- **The `pg` driver** (a pool of at most four connections, `application_name` `viafrei-database`) reads the ledger and runs the diagnostics. Every diagnostic runs in a read-only transaction with a statement timeout.

## The database and the workloads that wait on it

The service is the first thing that touches a fresh database and the gate every other workload passes through.

```mermaid
flowchart LR
  vdb["viafrei-database<br/>serve"]
  pg[("viafrei database<br/>PostgreSQL + PostGIS")]
  subgraph waiters["Workloads that use the database"]
    w1["Ingest workers"]
    w2["MCP server"]
    w3["Read-only dashboards"]
  end
  init["init container or<br/>compose waiter:<br/>poll /ready"]
  vdb -- "migrate, partitions, roles" --> pg
  init -- "GET :8080/ready" --> vdb
  init --> waiters
  waiters -- "connect as their own role" --> pg
```

Each workload waits until `/ready` answers `200`. Only then does it start, and it connects with its own narrowly granted role (see [[Roles and Access|Roles-and-Access]]). Nothing ever starts against a half-migrated schema.

## The life of `serve`

`serve` is the default command. In order, it:

1. reads and validates the configuration; a bad value stops the process at once, naming the variable but never its value;
2. opens the readiness port, and the interface port when `DB_HOST` is set;
3. starts the boot sequence: **migrate → partitions ensure (30 days) → role passwords**;
4. re-reads the ledger every `VF_DB_RECHECK_S` seconds (30), so `/ready` follows the database (a restore, another writer) and not only its own memory;
5. re-runs `partitions ensure` every `VF_DB_PARTITIONS_EVERY_H` hours (24).

A failed boot step does **not** end the process. The service stays up, `/ready` answers 503 with the reason, the interface explains it, and the step is retried with a backoff that starts at 30 seconds and doubles up to 10 minutes.

```mermaid
stateDiagram-v2
  state "NOT READY (503)" as NotReady
  state "READY head (200)" as Ready
  state "Backoff wait" as Backoff
  [*] --> Start
  Start --> Migrate: config valid, ports open
  Migrate --> Partitions: all migrations applied
  Migrate --> NotReady: failure or lock held
  Partitions --> Roles: ensure_daily_partitions ok
  Partitions --> NotReady: function raised
  Roles --> Ready: passwords applied or step skipped
  Roles --> NotReady: a required role failed
  NotReady --> Backoff
  Backoff --> Migrate: retry after 30 s, doubling to 10 min
  Ready --> Ready: ledger recheck, partitions ensure ok
  Ready --> NotReady: recheck finds pending or mismatch
  Ready --> NotReady: a later partitions ensure fails
  NotReady --> Ready: the next partitions ensure succeeds
```

Partition readiness is **not sticky**. After boot, every `partitions ensure` (the scheduled one, or the owner's action) sets it again: a failure clears `/ready`, and the next success restores it.

### What READY means

`/ready` answers `200 READY <head>` only when **all** of these hold:

- the ledger could be read;
- every migration the image carries (the baseline's versions and every file after it) is applied, with an equal checksum;
- the most recent `partitions ensure` succeeded (at boot, on the schedule or by the owner);
- every *required* role password was applied, or no role directory is configured (`VF_DB_ROLE_DIR` unset).

A database that a **newer** image has already migrated stays READY. Its extra versions are reported (as "ahead") but do not block, because migrations are additive and the older readers were written to tolerate them.

The `head` command answers the schema part of this question only: `READY <head>` (exit 0) or `NOT READY: <why>` (exit 1).

## One action at a time

Inside the process, only one action runs at a time; a second one is refused with "one action at a time". Across processes, `migrate` takes a PostgreSQL session advisory lock (`pg_try_advisory_lock`) for the length of the run. A second replica that cannot take it reports "another migrate is running", applies nothing and exits with 75 (retry later).

## Commands and exit codes

| Command | What it does |
|---|---|
| `serve` (default) | The service described above |
| `migrate [--dry-run]` | Apply pending migrations (or list them) |
| `partitions ensure [--days N]` | Create the daily partitions from 3 days back to today + N (default 7 on the CLI) |
| `check` | Read-only verdict: schema at head, today and tomorrow covered on every tick table |
| `head` | `READY <head>` or `NOT READY: <why>` |
| `status` | All diagnostics as JSON |
| `analyze <table>` | `ANALYZE` on one table, resolved from the catalogue |
| `lint [--root DIR]` | The migration lint |
| `export-migrations` | A tar of `db/baseline`, `db/migrations` and `db/roles` on stdout |
| `version` | `viafrei-database <version> schema-head <N>` |
| `ledger-compare <file\|->` | Compare an exported ledger with the baseline's `ledger.tsv`; needs no database |

| Exit code | Meaning |
|---|---|
| 0 | Done |
| 1 | Failed (for example a checksum mismatch) |
| 2 | Usage or configuration error |
| 75 | A lock timeout or another migrate running: retry later |
| other | `psql`'s own exit code for a failed statement |

## Configuration at a glance

All configuration comes from environment variables; the full table is on [[Deployment|Deployment]]. The ones that shape the architecture:

| Variable | Default | Effect |
|---|---|---|
| `DATABASE_URL` | required | The owner role's `postgresql://` URL |
| `VF_DB_READY_PORT` / `VF_DB_HTTP_PORT` | 8080 / 8090 | The two ports; they must differ |
| `DB_HOST` | unset | Without it the interface port is not opened at all |
| `VF_DB_ROLE_DIR` | unset | Without it the role step is skipped |
| `VF_DB_PARTITION_DAYS` | 30 (`serve`), 7 (CLI) | Days ahead for `partitions ensure` |
| `VF_DB_RECHECK_S` | 30 | Ledger recheck interval |
| `VF_DB_PARTITIONS_EVERY_H` | 24 | Partition keeper interval |
| `DB_MIGRATE_LOCK_ATTEMPTS` / `DB_MIGRATE_LOCK_PAUSE_S` | 4 (`serve`), 1 (CLI) / 20 | Retries per file on a lock timeout |

## The image

- Node on Alpine, base pinned by digest; `psql` 16 and `tini` installed at exact versions.
- Runs as uid/gid 10001 with no capabilities and a read-only root file system; `HOME` is `/tmp`, so mount a small tmpfs there.
- `tini` is PID 1; `SIGTERM` closes both listeners and the pool.
- The base image's `npm` and `npx` are removed, and the service runs no package manager.
- `db/` in the image holds the baseline, the migrations after it and the role SQL.
