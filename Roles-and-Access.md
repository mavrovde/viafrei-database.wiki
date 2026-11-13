# Roles and Access

The database has one **owner role** and six **service roles**. Each workload connects as the narrowest role that does its job.

## The owner role

The owner is the role in `DATABASE_URL`, the one viafrei-database connects as.

- The baseline makes it the owner of every object: the dump's original owner is replaced by `CURRENT_USER`, so the schema belongs to whoever applies it.
- It runs every migration, `ensure_daily_partitions` and the role-password step.
- It must be allowed to `set log_statement` (the role step switches statement logging off for its own session). In practice that is the role the database was created with.
- Anything not granted to a service role (for example writing the tick tables) is reachable only by the owner.

## The service roles

The baseline creates six login roles. Role attributes are cluster-wide, so the baseline creates a role only when it is missing and **refuses** one that exists with other attributes (see [[FAQ and Troubleshooting|FAQ-and-Troubleshooting]]). All six are `NOSUPERUSER NOCREATEROLE NOCREATEDB NOREPLICATION NOBYPASSRLS`.

| Role | Kind | Connection limit | Per-database settings | What it is granted |
|---|---|---|---|---|
| `viafrei_digest` | read-only | no limit | `default_transaction_read_only = on`, `statement_timeout = 5s` | `SELECT` on the `*_live` views of the data domains, a few reference tables and some budget columns in `control` |
| `viafrei_status` | read-only | no limit | `default_transaction_read_only = on`, `statement_timeout = 5s` | `SELECT` on the run ledgers, rollups and service counters |
| `viafrei_mcp` | reader with narrow writes | 32 | `statement_timeout = 10s` | `SELECT` across the data domains; column-level `INSERT`/`UPDATE` on a small set of tables it maintains, its usage counters among them; `EXECUTE` on the budget admission functions in `control` |
| `viafrei_translate` | narrow writer | 4 | `statement_timeout = 2s`, `lock_timeout = 1s` | `translation_cache` only |
| `viafrei_ops` | narrow writer | no limit | `statement_timeout = 5s` | Column-level `INSERT`/`UPDATE` on its audit, request and settings tables (`ops_audit`, `ops_requests`, `ops_passkeys`, `runtime_config`) and `control.set_budget` |
| `viafrei_ingestor` | writer in its own schemas | 60 | `statement_timeout = 120s` | `USAGE` on the `ingestor` and `domains` schemas only; reads and writes there; `EXECUTE` on `ingestor.register_feed`, `ingestor.project_run`, `ingestor.taken_feed_keys` |

Every service role also has `TimeZone = UTC` and an `idle_in_transaction_session_timeout` in this database.

### Read-only versus owner

- **Read-only** (`viafrei_digest`, `viafrei_status`): no write grant at all, and every transaction starts read-only, so even a bug cannot write. Short statement timeouts keep a slow query from piling up.
- **Narrow writers** (`viafrei_mcp`, `viafrei_translate`, `viafrei_ops`, `viafrei_ingestor`): writes are granted per column where possible, so a role can update the counters it owns and nothing else.
- **Owner**: everything, including DDL. Only viafrei-database (and an operator) should hold it.

## Who may read what

```mermaid
flowchart LR
  subgraph roles["Service roles"]
    dig["viafrei_digest<br/>read-only"]
    sta["viafrei_status<br/>read-only"]
    mcp["viafrei_mcp"]
    tr["viafrei_translate"]
    ops["viafrei_ops"]
    ing["viafrei_ingestor"]
  end
  subgraph data["public: data domains"]
    live["*_live views<br/>roads, transit, fuel, charging,<br/>parking, weather, places"]
    base["domain tables and ticks"]
  end
  subgraph led["public: ledgers"]
    runs["run ledgers, rollups,<br/>usage counters"]
    opsT["ops audit, requests,<br/>runtime_config"]
    tc["translation_cache"]
  end
  ctl["control schema<br/>budgets and admission"]
  ingS["ingestor and domains schemas"]
  owner["owner role<br/>viafrei-database"]

  dig -->|read| live
  sta -->|read| runs
  mcp -->|read| live
  mcp -->|read| base
  mcp -->|"write own counters"| runs
  mcp -->|execute| ctl
  tr -->|"read, write"| tc
  ops -->|"insert, update"| opsT
  ops -->|execute| ctl
  ing -->|"read, write"| ingS
  owner ==>|"owns everything"| data
  owner ==> led
  owner ==> ctl
  owner ==> ingS
```

The grants are part of the baseline and of the migrations after it. To see the exact list on a running database, ask the catalogue, for example:

```sql
select grantee, table_schema, table_name, privilege_type
  from information_schema.role_table_grants
 where grantee like 'viafrei\_%'
 order by grantee, table_schema, table_name;
```

## How the passwords arrive

The migrations create the roles **without** passwords. viafrei-database gives each role its password at boot, after the migrations, from a mounted secret. The repository owns the SQL (`db/roles/*.sql`); the deployment owns the secrets.

```mermaid
sequenceDiagram
  participant K as Secret volume
  participant S as viafrei-database
  participant P as psql
  participant DB as PostgreSQL
  S->>K: read VF_DB_ROLE_DIR/viafrei_mcp
  S->>S: check the value is one word of 16 to 200 safe characters
  S->>DB: does the role exist
  S->>P: stdin line 1 is the set-pw line, then mcp-role-password.sql
  P->>DB: switch statement logging off for this session
  P->>DB: alter role viafrei_mcp password from the pw variable
  S-->>S: log the outcome, never the value
```

1. `VF_DB_ROLE_DIR` points at a directory with **one file per role, named exactly like the role** (`viafrei_mcp`, `viafrei_ingestor`, …), each holding the password. Mount it read-only.
2. The value must be one word of 16 to 200 characters from `A-Z a-z 0-9 . _ ~ + = -` (for example the output of `openssl rand -hex 32`). Anything else is refused, and the value is never printed.
3. The password goes to `psql` as the **first line of stdin**, `\set pw <value>`, followed by the role's SQL file. It never appears in argv (which every user of the machine can read with `ps`) and never in a `-v` option.
4. Each SQL file first sets `log_min_duration_statement = -1`, `log_min_error_statement = panic` and `log_statement = 'none'` for its session, then runs `alter role … password :'pw'`. A slow-statement or error log cannot capture the value.
5. The step is idempotent: it runs on every boot.

### Required and optional roles

| Missing file or role for… | Result |
|---|---|
| `viafrei_mcp`, `viafrei_translate`, `viafrei_ops`, `viafrei_ingestor` | **Fatal**: the role step fails, `/ready` stays NOT READY, and the step is retried |
| `viafrei_status`, `viafrei_digest` | **Warning**: reported, does not block READY |

If `VF_DB_ROLE_DIR` is not set at all, the step is skipped and does not block READY. Use that for a database whose passwords you manage another way.

## The owner's password

The owner's password is part of `DATABASE_URL`. viafrei-database takes it out of the URL and hands it to `psql` in `PGPASSWORD`, never as an argument. Store `DATABASE_URL` as a secret, not as a plain environment value in a manifest.
