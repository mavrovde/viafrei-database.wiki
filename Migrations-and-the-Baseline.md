# Migrations and the Baseline

The schema is built from two sources, in this order:

1. **The baseline**: `db/baseline/0293_baseline.sql` and `db/baseline/ledger.tsv`. One frozen file that builds, on an empty database, the schema that versions 0001 to 0293 built, plus the ledger rows of those 293 versions.
2. **The migrations after it**: plain SQL files in `db/migrations/NNNN_slug.sql`, starting at **0294**.

Both are applied by the `migrate` command, and by `serve` at boot.

## The ledger

`schema_migrations` is the record of what has been applied. `migrate` creates it if it is missing:

| Column | Type | Meaning |
|---|---|---|
| `version` | `int`, primary key | The file's four-digit prefix as a number |
| `name` | `text` | The file name, for example `0294_example.sql` |
| `checksum` | `text` | Lower-case hex SHA-256 of the file's **bytes** (a BOM or a CRLF is part of it) |
| `applied_at` | `timestamptz` | When it was applied |

Every rule follows from these columns:

| The database holds… | The image carries… | Verdict |
|---|---|---|
| version with an equal checksum | the file | applied |
| no row for the version | the file | **pending**: will be applied |
| version with a different checksum | the file | **mismatch**: the run stops, never READY |
| version | no file (a newer image applied it) | **ahead**: reported, does not block |

Files are applied in name order. With the fixed four-digit prefix that is numeric order.

## The advisory lock

Before anything else, `migrate` takes a PostgreSQL **session advisory lock** with `pg_try_advisory_lock` on a dedicated connection and holds it for the whole run. If another process holds it, the run reports "another migrate is running", applies nothing and exits with **75**. Replicas that start together therefore never race; the losers simply retry later (at boot, `serve` retries with backoff).

## One transaction per file

Each file goes to `psql` on stdin, wrapped like this:

```sql
begin;
<the file's bytes>
<a newline>
insert into schema_migrations(version,name,checksum) values (…);
commit;
```

The file and its ledger row commit together or not at all. The extra newline after the file matters: without it, a file whose last line is a `--` comment would comment out the ledger insert and the commit.

### Files marked `-- no-transaction:`

PostgreSQL refuses `create index concurrently` inside a transaction. A file that needs it carries a line that **starts** with `-- no-transaction:` (with a reason) within its **first 20 lines**. Such a file is sent without `begin`/`commit`, and the ledger row is written only after the file succeeded. Because it can half-apply and be retried from the top, every statement in it must be idempotent (`if not exists` / `or replace`). The [[migration lint|Contributing-a-Migration]] enforces all of this.

### Lock timeouts

A statement that waits too long for a table lock fails with SQLSTATE **55P03**. The migrator recognises that code (from `psql`'s verbose error output, never from its wording) and retries the same file:

| Variable | `serve` | CLI |
|---|---|---|
| `DB_MIGRATE_LOCK_ATTEMPTS` | 4 | 1 |
| `DB_MIGRATE_LOCK_PAUSE_S` | 20 | 20 |

After the last attempt the run stops with exit **75**. Every file before it is applied; nothing of this one is. Any other failure stops the run at once with `psql`'s exit code and is not retried.

## Four cases at boot

The baseline only ever starts an **empty** database. What `migrate` does depends on how much of the baseline's 1..293 the ledger already holds.

The newest versions of the baseline may also ship as ordinary files in `db/migrations/`, under the same name and with the checksum `ledger.tsv` records for them. These are **carried files**. Today there is one: `0293_neutral_texts.sql`, the first migration written in this repository, which the baseline already contains. A carried file is how a database that stopped just before the baseline head reaches it.

```mermaid
sequenceDiagram
  autonumber
  participant M as migrate
  participant DB as PostgreSQL

  Note over M,DB: Case A, an empty database
  M->>DB: pg_try_advisory_lock
  M->>DB: create table if not exists schema_migrations
  M->>DB: read the ledger
  DB-->>M: no rows
  M->>DB: begin, 0293_baseline.sql, 293 ledger rows, commit
  M->>DB: each file from 0294, one transaction each
  M-->>M: head = newest version, exit 0

  Note over M,DB: Case B, a database at the baseline head
  M->>DB: read the ledger
  DB-->>M: versions 1 to 293, checksums equal to ledger.tsv
  M-->>M: skip the baseline
  M->>DB: pending files from 0294, one transaction each
  M-->>M: exit 0

  Note over M,DB: Case C, one step before the head
  M->>DB: read the ledger
  DB-->>M: versions 1 to 292
  M->>DB: carried file 0293_neutral_texts.sql, one transaction
  M->>DB: pending files from 0294
  M-->>M: exit 0

  Note over M,DB: Case D, anything else
  M->>DB: read the ledger
  DB-->>M: a gap, an older ledger, or a different checksum
  M-->>M: refuse, apply nothing, exit 1
```

Case C works only when the ledger holds exactly 1..k and **every** version from k+1 to 293 ships as a carried file. With one carried file, that means a ledger at exactly 292.

Case D covers three refusals, each with its own message:

- a baseline version is in the ledger with a **different checksum** than `ledger.tsv` says;
- the ledger holds **some but not all** of 1..293 and the image carries no file for every missing version ("the baseline only starts an EMPTY database");
- the ledger holds versions **above** the baseline but **none** of 1..293 ("not a database the baseline can start").

In every case the advisory lock is released at the end. See [[FAQ and Troubleshooting|FAQ-and-Troubleshooting]] for what to do about each.

`migrate --dry-run` takes the same path and prints `would apply …` instead of applying.

## How the baseline was made

The schema grew through 293 individual migrations, and replaying all of them on every new database took minutes. The baseline replaces them with one file. A database built from it holds the same schema, seed data and privileges as one built from the original files, and an existing database is never rewritten by it: the baseline runs only on an empty ledger.

| Property | What it means |
|---|---|
| **Frozen** | `db/baseline/` never changes. The lint treats both files like applied migrations: any edit fails. A schema change is always a new migration |
| **Schema and seed data only** | It is a scrubbed `pg_dump` of a database migrated from empty: every table, view, function, index and grant, plus the reference rows the migrations seeded. It carries no `schema_migrations` rows of its own and none of the dated daily partitions, which `partitions ensure` creates |
| **Plain `create database`** | It is generated in, and proven against, databases made with a plain `create database`, never the PostGIS image's default database. That one already holds extras no migration makes, so they stay out of the baseline. The baseline creates only `postgis`, `pg_trgm` and `pg_stat_statements` |
| **The ledger's grant** | `schema_migrations` is created by `migrate` before the baseline runs, so it is not in the dump. Its privileges are appended to the baseline as `GRANT` statements |
| **Owner-neutral** | The owner the dump was taken as becomes `CURRENT_USER`, so the schema belongs to whoever runs it |
| **Roles included** | The `viafrei_*` service roles are created when missing; a role that exists with other attributes is refused (see [[Roles and Access|Roles-and-Access]]) |
| **`ledger.tsv`** | Three tab-separated columns, `version`, `name`, `checksum`, one row per original version, contiguous from 1. These are the exact rows the original migrations wrote |

Because the baseline writes **the same ledger rows** as the original files did, a database that was migrated file by file before the baseline existed is already at the baseline head (case B), or one carried file away from it (case C). The baseline never runs on it.

`scripts/baseline.sh` makes and proves the baseline:

- `scripts/baseline.sh generate <originals-dir>` migrates an empty database (a plain `create database`) file by file with this repository's own image, dumps it, scrubs the dump (`scripts/baseline-scrub.ts`) and checks every `ledger.tsv` row against the SHA-256 of its original.
- `scripts/baseline.sh equivalence <originals-dir>` is the **equivalence proof**. Every database in it is a plain `create database`. It builds three empty clusters:
  - **A** is migrated from the original files;
  - **B** from the baseline and the carried files;
  - **C** takes the upgrade path: the original files up to just before the carried files, then this image, which must apply exactly the carried files.

  A and C are each compared with B. They must agree on roles, memberships and settings; on extensions and schemas; on every privilege (each relation, column, function, schema and default privilege, `schema_migrations` included); on the columns of every relation; on the schema dump and the data dump (after normalising the dump tool's harmless differences); on every function's code; and on the ledger. B must then pass `partitions ensure` and `check`. Finally the baseline is applied once more to a database that already holds the PostGIS image's extras (the production shape). It must reach head, pass `check`, and hold the same columns and privileges outside the extras' schemas. Run it whenever the baseline, the migrate code or the PostgreSQL version changes.

The original files are not needed to run the image: `ledger.tsv` carries their names and checksums, and that is all the migrator compares.

## `ledger-compare`

Before you point a new image at an existing database, you can check offline that its ledger agrees with the baseline. `ledger-compare` needs no database connection:

```bash
psql "$DATABASE_URL" -At -c "select version, name, checksum from schema_migrations order by version" > ledger.txt
docker run --rm -i ghcr.io/mavrovde/viafrei-database:<version> ledger-compare - < ledger.txt
```

It accepts tab- or `|`-separated rows (the header is optional) and names every baseline version that is missing, named differently or has another checksum. Versions above the baseline are counted, not compared. Exit 0 means all 293 versions are equal.

## See also

- [[Contributing a Migration|Contributing-a-Migration]]: the rules for a new file.
- [[Architecture|Architecture]]: how `migrate` fits into `serve`.
