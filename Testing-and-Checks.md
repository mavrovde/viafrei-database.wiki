# Testing and Checks

Every pull request and every push to `main` runs the full set of checks. A release can only be cut from a commit on which the **CI** and **Security** workflows concluded successfully (see [[Releases and Images|Releases-and-Images]]).

## The pipeline

```mermaid
flowchart LR
  ev["Pull request<br/>or push to main"]
  subgraph ci["CI workflow"]
    lint["Lint<br/>typecheck, eslint, shell syntax,<br/>actionlint with shellcheck"]
    unit["Unit tests"]
    ml["Migration lint"]
    integ["Integration tests<br/>PostGIS"]
    img["Image<br/>build, Trivy, smoke"]
  end
  subgraph sec["Security workflow"]
    codeql["CodeQL"]
    dep["Dependency review<br/>pull requests only"]
    gl["gitleaks<br/>full history"]
    zap["OWASP ZAP<br/>against the container"]
  end
  sc["Scorecard<br/>main and weekly"]
  gate["Release gate<br/>CI and Security green<br/>on the tagged commit"]
  ev --> ci
  ev --> sec
  ci --> gate
  sec --> gate
  ev -.->|push to main| sc
```

Each check, and what starts it:

| Check | Workflow | Runs on |
|---|---|---|
| Type checking and linting, and actionlint (with shellcheck) over every workflow | CI (`ci.yml`) | Every pull request and every push to `main` |
| Unit tests, and the integration test against PostGIS | CI | Every pull request and every push to `main` |
| Migration lint | CI | Every pull request and every push to `main` |
| Image build, Trivy and the image smoke test | CI | Every pull request and every push to `main` |
| CodeQL (SAST) | Security (`security.yml`) | Every pull request, every push to `main`, and weekly |
| Dependency review | Security | Pull requests only (it compares a change with its base) |
| gitleaks over the full history | Security | Every pull request, every push to `main`, and weekly |
| OWASP ZAP baseline scan against the built container (DAST) | Security | Every pull request, every push to `main`, and weekly |
| OpenSSF Scorecard | Scorecard (`scorecard.yml`) | Every push to `main`, weekly, and on a branch-protection change |
| The release pull request, the draft release and the tag | Release Please (`release-please.yml`) | When CI or Security completes on a push to `main` (it goes on only when both succeeded), or by hand on `main` |
| The release jobs | Release (`release.yml`) | Always on a version tag: started by release-please's dispatch, by a pushed tag, or by hand on the tag |

The CI workflow has no schedule. CI, Security and Scorecard can also be started by hand. A release needs **both** the CI and the Security workflow to have concluded successfully on the tagged commit.

Every action is pinned by commit SHA, and container images used by the checks are pinned by digest. Dependabot proposes updates weekly, after a seven-day cooldown for version updates.

## Unit tests

```bash
npm ci
npm run typecheck && npm run lint && npm test
```

- Vitest, no database, no network, no Docker.
- Every test is held to a **two-second** ceiling (`testTimeout` in `vitest.config.ts`).
- The pure parts carry the logic, so every rule is a unit test: the readiness rule, the ledger comparison, the migration lint, the access policy, the sign-in, the confirmation tokens, the configuration parser, the baseline reader.
- **Golden tests** pin the exact bytes the migrator sends to `psql` for a set of recorded cases (wrapped file, `-- no-transaction:` file, trailing comment, CRLF, lock-timeout retry, lock attempts exhausted). A change that alters what reaches the database fails them.
- **Workflow tests** read the release rules off the workflow files themselves (pins, permissions, the publish-only-on-a-confirmed-release rule), so a workflow edit cannot quietly weaken them.

### Coverage

```bash
TEST_DATABASE_URL=postgresql://postgres:<password>@127.0.0.1:5432/<empty database> npm run coverage
```

Coverage is measured over **both** layers in one run: the unit suite and the from-empty database run below, merged into one report (`vitest.coverage.config.ts`). CI runs it in the Integration tests (PostGIS) job, so the database paths count. Coverage is enforced: CI fails below the coverage thresholds in the vitest config. The job writes a summary, checks that the coverage badge in the README matches the measurement, and keeps the report as an artifact.

## Integration test on PostGIS

```bash
TEST_DATABASE_URL=postgresql://postgres:<password>@127.0.0.1:5432/<empty database> npm run test:db
```

One test, run through the same service code the image runs: **every migration from an empty PostGIS 16-3.4 database to head**. In CI the empty database is made with a plain `create database viafrei_empty`, not the image's default database, so the PostGIS image's extras are not in it. It needs `psql` 16 on `PATH`. It is the one test allowed past two seconds (it takes minutes).

Without `TEST_DATABASE_URL` it is skipped, **unless** `VF_REQUIRE_DB=1` is set; then a missing database is a failure, so CI can never report green about a test that did not run. CI runs it as part of the coverage run, with `VF_REQUIRE_DB=1`.

## Migration lint

```bash
npm run lint:migrations      # the same as: viafrei-db lint
```

The CI job first refuses a tree with no schema file to lint (a lint over nothing would pass), then runs the lint with the full git history, because one rule compares every file with `origin/main`. The rules are on [[Contributing a Migration|Contributing-a-Migration]].

## Mutation tests

```bash
npm run mutate
```

`scripts/mutate.ts` plants thirteen small, plausible bugs in the readiness logic (`src/migrations/plan.ts`), one at a time: an unreadable ledger counted as ready, a mismatch that does not block, a skipped partitions or role step, and so on. The relevant test files must fail on every one of them, or they do not guard what they claim. The file is restored after each mutant, also on an interrupted run. Run it locally when you change the readiness logic or its tests.

## Image smoke test

```bash
scripts/image-smoke.sh                 # builds viafrei-database:smoke
IMAGE=<ref> scripts/image-smoke.sh     # uses an existing image
```

Against a throwaway PostGIS on a private Docker network it proves the image's claims:

- it runs as a non-root uid, with a read-only root file system, no capabilities and no new privileges;
- `help`, `version` and `export-migrations` work without a database;
- `serve` answers `/healthz` at once and `/ready` with `READY <head>` after migrating an empty database; `head` agrees and `check` passes;
- the interface serves the allow-listed network, refuses another address with `403` and an empty body, and answers a `Host` that is neither `DB_HOST` nor a loopback name with `421`.

It removes every container and the network on every exit path. CI runs it on every change; the release runs it again against the published digest.

## Security scans

| Check | Tool | Outcome |
|---|---|---|
| Image vulnerabilities | Trivy, in the CI Image job | Fails on HIGH or CRITICAL findings that have a fix; results uploaded to code scanning |
| Static analysis (SAST) | CodeQL, `security-extended` queries, JavaScript/TypeScript | Reports its findings to code scanning |
| Dependencies | GitHub dependency review, pull requests only | Fails on a vulnerability of moderate severity or above, or any licence outside the allow list (0BSD, Apache-2.0, BlueOak-1.0.0, BSD-2-Clause, BSD-3-Clause, ISC, MIT, MPL-2.0) |
| Secrets | gitleaks over **every commit** of the history, output redacted | Fails on any finding |
| Dynamic analysis (DAST) | OWASP ZAP baseline scan against the interface of the built container, serving a throwaway PostGIS (`scripts/zap-scan.sh`) | Any alert, at any risk level, fails unless `scripts/zap-rules.tsv` marks its rule IGNORE with a reason; also fails if the container never answers READY |
| Supply-chain posture | OpenSSF Scorecard | Reports to code scanning and the public Scorecard API |

Each line of `scripts/zap-rules.tsv` is a rule id, a verdict and a reason in parentheses. The verdict is one of `IGNORE`, `WARN`, `FAIL`, `INFO` or `OUTOFSCOPE`, but only `IGNORE` excuses an alert; any other verdict leaves its alerts failing the run. Four rules are ignored today, each with its reason in the file:

| Rule | Name | Why it is ignored |
|---|---|---|
| 10049 | Storable and Cacheable Content | Informational; every response carries `Cache-Control: no-store` |
| 10096 | Timestamp Disclosure | The page shows the server time and migration times on purpose |
| 10111 | Authentication Request Identified | Informational; a sign-in form exists, and a POST without the interface's own `Origin` is refused |
| 10202 | Absence of Anti-CSRF Tokens | The sign-in form carries none on purpose: every POST needs the interface's `Origin`, the session cookie is `SameSite=Strict`, and every POST after sign-in carries a session-bound CSRF token |

The ZAP scan runs from the allow-listed network, so it sees what an owner sees (the diagnostics page and the sign-in form). The actions behind the sign-in are covered by the unit tests. Nothing in these scans reaches a real database or a public host.

## Baseline equivalence

When the baseline, the migrate code or the PostgreSQL version changes, `scripts/baseline.sh equivalence` proves that a database built from the baseline equals one built from the original migrations. See [[Migrations and the Baseline|Migrations-and-the-Baseline]].

## Running everything locally

```bash
npm ci
npm run typecheck && npm run lint && npm test
npm run lint:migrations
TEST_DATABASE_URL=postgresql://… npm run test:db
TEST_DATABASE_URL=postgresql://… npm run coverage
scripts/image-smoke.sh
docker build -t viafrei-database:local . && IMAGE=viafrei-database:local scripts/zap-scan.sh
npm run mutate
```

You need Node 26, Docker, and for the integration test an empty PostGIS 16-3.4 database and `psql` 16.
