# FAQ and Troubleshooting

Start with the service's own words. `GET /ready` on port 8080 says `NOT READY: <why>`, and the log and `viafrei-db check` say more. Each section below starts from a message you can see.

## `/ready` says NOT READY

`/ready` answers `READY <head>` only when three things hold together: the schema is at head, the most recent partitions ensure succeeded, and the role passwords were applied (when `VF_DB_ROLE_DIR` is set). They are judged in this order, and the first one that fails is the reason shown.

```mermaid
flowchart TB
  s{"Schema at head?"} -- no --> r1["NOT READY: schema not at head: ..."]
  s -- yes --> p0{"Partitions ensured yet?"}
  p0 -- no --> r2["NOT READY: partitions not ensured yet"]
  p0 -- yes --> p1{"Most recent ensure succeeded?"}
  p1 -- no --> r3["NOT READY: partitions ensure failed"]
  p1 -- yes --> o0{"Role passwords applied yet?"}
  o0 -- no --> r4["NOT READY: role passwords not applied yet"]
  o0 -- yes --> o1{"Every required role applied?"}
  o1 -- no --> r5["NOT READY: a required role password could not be applied"]
  o1 -- yes --> ok["READY head"]
```

| Reason | What it means | What to do |
|---|---|---|
| `schema not at head: the ledger (schema_migrations) could not be read` | The service cannot read the ledger: the database is down, the URL is wrong, or the table is missing | Check `DATABASE_URL` and that the database accepts connections. The migrate step creates the table on its next attempt |
| `schema not at head: this image carries no migration` | The image has no baseline and no files | The image is broken. Use a released image |
| `schema not at head: N applied migration(s) differ from this image's files, first …` | A **checksum mismatch** (below) | Never migrate past it. See [Checksum mismatch](#checksum-mismatch) |
| `schema not at head: N migration(s) pending, first …; image head …` | Migrations are still waiting, or the last attempt failed | Read the log for the failed file. The boot retries with a growing back-off (30 seconds, doubling to 10 minutes) |
| `partitions not ensured yet` | The boot has not reached the partitions step | Wait. It follows the migrate step |
| `partitions ensure failed` | The most recent `ensure_daily_partitions` raised: at boot, on the schedule or from the owner's action | Fix the cause (see [A missing partition](#a-missing-partition)). The next ensure that succeeds restores READY |
| `role passwords not applied yet` | The boot has not reached the roles step | Wait |
| `a required role password could not be applied` | A required role's password file is missing or unusable, the role does not exist, or `psql` failed | See [Role passwords](#role-passwords) |

Versions in the ledger that the image does not carry ("ahead") do **not** make it NOT READY. See [The ledger is ahead of the image](#the-ledger-is-ahead-of-the-image).

## Checksum mismatch

```text
✗ 0294_example.sql is applied with a different checksum — never edit an applied migration
✗ 0123_….sql is applied with a different checksum than the baseline's ledger.tsv — never edit an applied migration
```

The ledger stores the SHA-256 of every applied file. The image's copy of that file now has different bytes. Files before it were applied; nothing after it is.

- **Never** "fix" it by updating the checksum in `schema_migrations`. That hides a database that may not match the schema the image believes in.
- If the file was edited after it was applied, restore the original bytes and ship that image. Put the intended change in a **new** migration.
- If the database is the odd one out (someone changed its ledger by hand), restore it from a dump, or bring it back to the original rows the files wrote.
- Line endings count: a file saved with CRLF has a different checksum.

The [[migration lint|Contributing-a-Migration]] stops an edited file before it reaches `main`.

## A partial ledger

```text
✗ the ledger holds K of the baseline's 293 versions (first missing: …) — the baseline only starts an EMPTY database, …
✗ the ledger holds versions above the baseline but none of 1..293 — this is not a database the baseline can start
```

The baseline (versions 1..293 in one file) runs only on a database whose ledger is **empty**. A ledger at exactly 1..292 is finished by the carried file `0293_neutral_texts.sql`. Anything else in between is refused, because one file cannot finish a half-built schema. See [[Migrations and the Baseline|Migrations-and-the-Baseline]].

What to do:

- **A new database**: point the service at an empty database. It applies the baseline in one transaction, so a failure leaves the ledger empty again.
- **An existing database at an older version**: bring it to version 292 or 293 first with the original migrations, then deploy this image.
- **Rows above 293 but none below**: this is not a ViaFrei schema, or its ledger was cleared. Do not point the service at it.

Before you switch an existing database to this image, check it offline with `ledger-compare` (see [[Migrations and the Baseline|Migrations-and-the-Baseline]]).

## A missing partition

Tick tables have **no default partition**. An insert for a day without a partition fails with PostgreSQL's `no partition of relation … found for row`. `check` reports it first:

```text
✗ <table> has no partition for now — a tick for now is refused (there is no default partition to take it)
✗ <table> has no partition for tomorrow — run partitions ensure
```

Create the missing days:

```bash
viafrei-db partitions ensure --days 30
```

This covers three days back to today+30 and is safe to run at any time. `serve` already runs it at boot and every `VF_DB_PARTITIONS_EVERY_H` hours. The interface's `partitions` action does the same.

Partition readiness is not sticky. After boot, every ensure inside the running service (the scheduled one or the owner's action) sets it again: a failure clears `/ready`, and the next success restores it. A one-off `viafrei-db partitions ensure` is a separate process. It creates the partitions but does not change the running service's `/ready`. To restore READY at once, run the interface's `partitions` action, or wait for the next scheduled ensure.

If `ensure_daily_partitions` itself raises, read its message:

| Message starts with | Cause | Fix |
|---|---|---|
| `no row in partition_settings` | The floor of tick tables is missing | Restore the row with the count of tick tables (the message gives the statement) |
| `N range-partitioned table(s) keyed on observed_at …, expected at least M` | A tick table left the schedule: renamed, no longer partitioned, or keyed on another column | Restore the table's partitioning in a new migration, or lower the floor in one if the table was retired on purpose |
| `range-partitioned table(s) outside the daily schedule` | A range-partitioned table is keyed on something other than `observed_at` | Key it on `observed_at`, or add it to the function's `daily_exempt` list in a new migration and say why |

A tick older than the oldest partition is refused as well. That is deliberate: there is no default partition to catch it, so a wrong timestamp fails loudly. See [[Partitioning|Partitioning]].

## Role passwords

The log names each role and what happened. The password itself is never printed.

| Log line | Cause | Fix |
|---|---|---|
| `<role>: no password file was mounted` | No file named exactly like the role in `VF_DB_ROLE_DIR` | Mount the secret with one key per role |
| `<role>: the mounted password is not one word of 16-200 letters, digits or ._~+=-` | The file's content is not usable | Generate a new one, for example `openssl rand -hex 32` |
| `<role>: the role does not exist after the migrations ran` | The role is missing | The migrations create it. Check that the schema is at head |
| `<role>: the database could not be asked whether the role exists` or `the password could not be applied (psql exit N)` | The database failed | Check the database and the owner's rights |

For `viafrei_mcp`, `viafrei_translate`, `viafrei_ops` and `viafrei_ingestor` this is fatal: `/ready` stays NOT READY. For `viafrei_status` and `viafrei_digest` it is a warning, and READY is not held back. See [[Roles and Access|Roles-and-Access]].

## A role already exists with other attributes

```text
ERROR:  role viafrei_mcp exists with other attributes than the baseline gives it; align it first (role attributes are cluster-wide and never altered here)
```

Roles belong to the whole PostgreSQL cluster, not to one database. If a role of that name already exists (for example from another database in the same cluster), the baseline checks its attributes and **refuses** to change them. The whole baseline transaction rolls back, and the ledger stays empty.

Every service role must be `NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN NOREPLICATION NOBYPASSRLS`. Three of them also have a connection limit, which is checked too:

| Role | Connection limit |
|---|---|
| `viafrei_ingestor` | 60 |
| `viafrei_mcp` | 32 |
| `viafrei_translate` | 4 |

Compare the existing role:

```sql
select rolname, rolsuper, rolinherit, rolcreaterole, rolcreatedb, rolcanlogin,
       rolreplication, rolbypassrls, rolconnlimit
from pg_catalog.pg_roles
where rolname like 'viafrei\_%';
```

If the role is meant for this database, align it by hand as a superuser, then restart the service:

```sql
alter role viafrei_mcp with nosuperuser inherit nocreaterole nocreatedb login noreplication nobypassrls connection limit 32;
```

If it belongs to something else, use a separate PostgreSQL cluster. Two schemas in one cluster share their roles.

## Exit code 75

```text
✗ another migrate is running against this database (advisory lock held) — nothing applied
✗ <file>: lock timeout (SQLSTATE 55P03) on all N attempt(s) — a long transaction holds its table; …
```

75 means "try again later". Either:

- another `migrate` holds the advisory lock. Wait for it to finish, then retry. A second process never applies anything at the same time;
- a long transaction holds a table the file needs. Find it on the interface's Activity section (waiting locks and their blockers), let it finish or end it, then retry. `serve` retries a lock timeout `DB_MIGRATE_LOCK_ATTEMPTS` times (4) with `DB_MIGRATE_LOCK_PAUSE_S` (20) seconds between attempts.

Nothing of the file that timed out is applied. Every file before it is.

## The ledger is ahead of the image

```text
⚠ the ledger holds N version(s) this image does not carry (newest …): a newer image migrated this database
```

A newer image already migrated this database, and you are running an older one (a rollback, or two images during an upgrade). This does not block READY, because migrations are additive. Move to the newer image when you can. Do not delete the extra ledger rows.

## Where is …?

- **The coverage thresholds?** In the vitest config (`vitest.coverage.config.ts`). CI fails below them. See [[Testing and Checks|Testing-and-Checks]].
- **Retention of old ticks?** Not in this service. It creates partitions and never drops them. See [[Partitioning|Partitioning]].
- **A default partition?** There is none, on purpose. `check` warns if one appears.
