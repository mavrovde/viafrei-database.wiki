# Contributing a Migration

A schema change is always a **new migration file**. The baseline (`db/baseline/`) is frozen, and an applied file is never edited. This page walks through writing one, from the number to the pull request.

```mermaid
flowchart LR
  n["Next number<br/>NNNN_slug.sql"] --> w["Write the SQL<br/>and the rollback note"]
  w --> c{"Uses concurrently?"}
  c -- yes --> m["no-transaction line,<br/>idempotent statements"]
  c -- no --> l["npm run lint:migrations"]
  m --> l
  l --> t["npm run test:db<br/>from an empty database"]
  t --> pr["Pull request"]
  pr --> f["On main: frozen"]
```

## Step by step

### 1. Pick the next number

Migrations live in `db/migrations/NNNN_slug.sql` and continue after the baseline, which stands for versions 0001 to 0293. The one file already there, `0293_neutral_texts.sql`, is a carried file the baseline contains (see [[Migrations and the Baseline|Migrations-and-the-Baseline]]). The **next new migration is `0294`**, and every file after it takes the next number, with no gap and no duplicate.

- The prefix is four digits, then `_`, then a slug that starts with a lower-case letter, digit or underscore. Keep the whole slug lower case: `0294_fuel_prices_station_index.sql`.
- If two pull requests take the same number, the second one renumbers before it merges.

### 2. Follow the schema conventions

- `timestamptz` only, stored in UTC; never `timestamp` without a time zone.
- `numeric` for money (prices are `numeric(6,3)`), never a float.
- `geography(Point,4326)` with a GiST index for locations.
- Plural snake_case table names; provider identifiers as `text`.
- A new **tick table** is append-only and `partition by range (observed_at)`, with **no** default partition. It joins the daily schedule by that key alone. Raise `partition_settings.min_daily_tables` in the same migration so the floor keeps guarding it. A range-partitioned table keyed on anything else makes `ensure_daily_partitions` raise, unless a new migration adds it to the function's `daily_exempt` list and says why.
- If a service role must read or write the new object, add the `grant` in the same migration (see [[Roles and Access|Roles-and-Access]]).

More on these on [[Data Model|Data-Model]] and [[Partitioning|Partitioning]].

### 3. Write the file, ending with a rollback note

Every file ends with a `-- rollback:` comment that says how to undo it. It must include the statement that deletes **its own** ledger row, or say `irreversible:` and what a restore needs. The file must end with a newline.

An ordinary migration (applied inside one transaction, together with its ledger row):

```sql
-- 0294_example_table.sql (illustrative)
create table if not exists example_notes (
  id         bigint generated always as identity primary key,
  note       text not null,
  created_at timestamptz not null default now()
);

-- rollback: drop table if exists example_notes; delete from schema_migrations where version = 294;
```

An irreversible one says so:

```sql
-- rollback: irreversible: drops data from example_notes; restore the table from a dump taken before this migration.
```

### 4. `concurrently` gets its own file and its own line

PostgreSQL refuses `create index concurrently` inside a transaction, and the migrator wraps every file in one. A file that runs something `concurrently`:

- carries a line that **starts with** `-- no-transaction:` and gives the reason, within its **first 20 lines**;
- makes every statement **idempotent** (`if not exists` / `or replace`), because it can half-apply and be retried from the top;
- contains nothing that does not need it, because the marker costs atomicity.

```sql
-- 0295_gazetteer_population_index.sql (illustrative)
-- no-transaction: create index concurrently must not run inside a transaction
create index concurrently if not exists gazetteer_places_population
  on gazetteer_places (population);

-- rollback: drop index concurrently if exists gazetteer_places_population; delete from schema_migrations where version = 295;
```

PostgreSQL cannot build an index concurrently on a partitioned table's parent, so for a tick table plan the index differently.

### 5. Run the lint

```bash
npm run lint:migrations
```

The lint (`viafrei-db lint`) checks:

| Rule | What it refuses |
|---|---|
| Name | A file not matching `NNNN_slug.sql` with a lower-case slug start |
| Numbering | A gap or duplicate; numbering must continue from the baseline's head + 1 |
| Baseline | An invalid `ledger.tsv`, or anything but one `NNNN_baseline.sql` numbered at its last version |
| Rollback note | A file without `-- rollback:` |
| Own ledger row | A rollback note that does not say how to delete its own ledger row (or is not `irreversible`), or names another file's version or name |
| No edits | A file (or a baseline file) that differs from its copy on `origin/main` |
| Newline | A file that does not end in a newline |
| `concurrently` | A file that runs something concurrently without a `-- no-transaction:` line |
| Marker position | A marker that is not a line of its own within the first 20 lines |
| Useless marker | A marked file that runs nothing concurrently |
| Idempotence | A marked file without `if not exists` / `or replace` |

The no-edit rule needs `origin/main`. In a shallow clone without it the lint refuses rather than passing; fetch the full history.

### 6. Test it from empty

```bash
TEST_DATABASE_URL=postgresql://postgres:<password>@127.0.0.1:5432/<empty database> npm run test:db
```

This applies the baseline and every migration, yours included, to an empty PostGIS 16-3.4 through the same code the image runs. Then try the service against a database already at the previous head:

```bash
viafrei-db migrate --dry-run   # lists your file as pending
viafrei-db migrate             # applies it
viafrei-db migrate             # applies nothing the second time
viafrei-db check               # schema at head, partitions covered
```

Run the rollback note by hand once, then `migrate` again, to prove the note works.

### 7. Open the pull request

- One topic per pull request, with a Conventional Commit title (`feat:`, `fix:`, `docs:`, `deps:`, `ci:`…). See [Commits decide the version](#commits-decide-the-version).
- For a migration that adds a query path, include the `EXPLAIN (ANALYZE, BUFFERS)` of the query it serves.
- Never put a real credential, host, address or production figure in a file, a comment or a test fixture. The secret scan reads the whole history.

Once it is on `main`, the file is **frozen**: a later change is the next number, never an edit.

## Commits decide the version

Pull requests are squashed, so the pull request's title becomes the commit on `main`, and the commits on `main` decide the next version. release-please reads them and keeps a release pull request open with the version bump and the `CHANGELOG.md` section (see [[Releases and Images|Releases-and-Images]]).

| Title | Effect while the version is `0.x` |
|---|---|
| `feat:` | Raises the minor |
| `fix:` | Raises the patch |
| `feat!:` or a `BREAKING CHANGE:` footer | Raises the minor too |
| `docs:`, `deps:`, `ci:`, `build:`, `perf:`, `refactor:`, `revert:` | Listed in the changelog, raise the patch |
| `test:`, `chore:`, `style:` | Left out of the changelog, release nothing on their own |

- **Never hand-edit** a released section of `CHANGELOG.md` or the version in `package.json`. The release pull request writes both.
- release-please adds its own labels, `autorelease: pending` and `autorelease: tagged`, to the release pull request.

### The one Actions setting

The repository allows GitHub Actions to create pull requests (Settings, Actions, General, Workflow permissions: "Allow GitHub Actions to create and approve pull requests"). release-please needs it, because it opens the release pull request with the workflow's built-in token.

This is low risk here for two reasons:

- `main` requires 0 approving reviews, so an approval by the token unlocks nothing;
- `release-please.yml` is the only workflow granted `pull-requests: write`.

## Checklist

- [ ] The number is the next one after the newest file (or `0294` for the first).
- [ ] The slug is lower case.
- [ ] `timestamptz`, `numeric` for money, `geography(Point,4326)` + GiST for locations.
- [ ] A new tick table is `partition by range (observed_at)` with no default partition, and `partition_settings.min_daily_tables` is raised.
- [ ] Grants for the service roles that need the new object.
- [ ] A `-- rollback:` note that deletes this file's own ledger row, or says `irreversible:`.
- [ ] `concurrently` only in a file with a `-- no-transaction:` line in its first 20 lines, every statement idempotent.
- [ ] The file ends with a newline.
- [ ] `npm run lint:migrations` passes.
- [ ] `npm run test:db` passes from an empty database.
- [ ] `EXPLAIN (ANALYZE, BUFFERS)` in the pull request for a new query path.
- [ ] No applied file and nothing in `db/baseline/` was edited.
- [ ] The pull request title is a Conventional Commit; `CHANGELOG.md` and the version in `package.json` are untouched.
