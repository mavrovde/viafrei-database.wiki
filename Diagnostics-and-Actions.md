# Diagnostics and Actions

When `DB_HOST` is set, viafrei-database opens a second port, **8090**, with a small, server-rendered page about the database. It has no JavaScript. A signed-in owner can also run **four safe actions** from it. Without `DB_HOST`, the port is not opened at all and the service answers readiness only.

## What the page shows

| Section | Content |
|---|---|
| Readiness | READY or NOT READY with the reason, the image head and the database head, pending and mismatched files, versions the database holds that the image does not carry |
| Last runs | The last migrate and the last action: trigger, start, duration, outcome and output |
| Versions and size | PostgreSQL and PostGIS versions, total database size, the largest relations (a partitioned table counts its partitions) |
| Partition window | Per tick table: number of daily partitions, oldest and newest bound, whether now and tomorrow are covered, whether a default partition exists and holds rows |
| Activity | Connections by role and state; queries running for more than 30 seconds; waiting locks and the sessions that block them |
| Maintenance | Autovacuum activity, tables with dead tuples, the oldest transaction ids (wraparound age) |
| Ledger | The newest rows of `schema_migrations` |

`GET /api/status.json` returns the same as JSON, and `viafrei-db status` prints it on the command line.

Every diagnostic query runs inside `begin transaction read only` with a 5-second statement timeout. Running queries are shown with every string literal replaced by `'?'`, and a query that mentions a password is not shown at all.

## The four safe actions

| Action | Subject | What it does |
|---|---|---|
| `migrate` | none | Applies pending migrations, exactly like the CLI (advisory lock, ledger, checksums) |
| `partitions` | days ahead, 0 to 400 | `ensure_daily_partitions(days)` |
| `analyze` | a table name | `ANALYZE` on one table, partitioned table or materialized view |
| `check` | none | The read-only verdict: schema at head, today and tomorrow covered |

Nothing drops, truncates or deletes. All four are idempotent, and only one action runs at a time in the process. An action is started and not awaited: the page shows it as running and then shows its result.

For `analyze`, the name must look like `name` or `schema.name` in lower-case letters, digits and underscores. It is then resolved through the catalogue (`to_regclass`) and quoted with `quote_ident`. The text you type never reaches the SQL directly.

## Security model

The interface is built so that a wrong configuration fails closed.

```mermaid
flowchart LR
  user["Owner's browser"] --> edge["Reverse proxy or ingress<br/>allow-list layer 1"]
  edge --> svc["viafrei-database :8090<br/>allow-list layer 2<br/>Host check"]
  svc -->|"GET"| page["Diagnostics page"]
  svc -->|"POST with session,<br/>Origin, CSRF, confirmation"| act["Safe actions"]
  outsider["Any other address"] -.->|"403, empty body"| edge
```

### Two allow-lists

1. **At the edge.** Put the interface behind a reverse proxy or ingress that admits only your addresses, so a refused request never reaches the container.
2. **In the service.** `DB_ALLOW_CIDR` is a comma-separated list of CIDRs. Empty means **deny everything**. A malformed entry stops the process at boot.

`X-Forwarded-For` is believed only when the direct peer is inside `DB_TRUSTED_PROXY_CIDR` (your proxy's network). It is read from the right: the client is the rightmost hop that is not itself a trusted proxy. From any other peer the header is ignored. The two lists must not overlap.

A refusal is `403` with an **empty body**, so it reveals nothing about what is behind it. The log line records the outcome, never the address. The `Host` header must be `DB_HOST` or a loopback name (`localhost`, `127.0.0.1`, `::1`). Any other `Host` gets `421`.

### Sign-in

- The owner's token is never stored. The deployment holds only its SHA-256, `DB_OWNER_TOKEN_SHA256`, and a sign-in compares digests in constant time.
- Failed sign-ins are rate-limited: five per address and twenty overall per fifteen minutes, then `429`.
- A successful sign-in sets the session cookie **`__Host-vf_db`**: `Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/`, no `Domain`, valid eight hours, signed with HMAC-SHA256 under `DB_SESSION_SECRET`.
- The process also remembers the sessions it issued. **Signing out revokes** the session on the server, so a copied cookie stops working, and a restart signs everyone out.
- Without `DB_OWNER_TOKEN_SHA256` and `DB_SESSION_SECRET` (they are set together or not at all), actions are switched off and the page is read-only.

### Every POST

- an `Origin` header naming `https://<DB_HOST>` (a loopback origin is accepted only when `DB_HOST` itself is loopback);
- after sign-in, a **CSRF token** bound to the session (the sign-in form itself carries none; the `Origin` check protects it);
- a form body of at most 4 KB, `application/x-www-form-urlencoded`.

### Single-use confirmation

Every action needs a confirmation token. It is minted on the confirm page, **bound to the session, the action and its subject**, valid for **two minutes**, and accepted **once**.

### Headers

Every response of the interface carries these headers:

| Header | Value |
|---|---|
| `Content-Security-Policy` | `default-src 'none'; style-src 'self'; form-action 'self'; frame-ancestors 'none'; base-uri 'none'` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `no-referrer` |
| `Cache-Control` | `no-store` |
| `X-Frame-Options` | `DENY` |
| `Permissions-Policy` | `accelerometer=(), camera=(), geolocation=(), gyroscope=(), magnetometer=(), microphone=(), payment=(), usb=()` |
| `Cross-Origin-Opener-Policy` | `same-origin` |
| `Cross-Origin-Resource-Policy` | `same-origin` |
| `Cross-Origin-Embedder-Policy` | `require-corp` |

There is no script and no framing. The page carries `noindex,nofollow`.

The service speaks plain HTTP. HSTS (`Strict-Transport-Security`) is set by the TLS-terminating proxy in front of the interface, not by the service.

The readiness port (8080) answers plain text and carries only `X-Content-Type-Options: nosniff` and `Cache-Control: no-store`.

### Why one replica

Sessions, single-use confirmations and the sign-in rate limit live in the process. Behind two replicas a confirmation could be used twice, the rate limit would double, and a sign-out on one replica would not revoke the session on the other. Run the interface on **one replica**; see [[Deployment|Deployment]].

## A confirmed action, step by step

```mermaid
sequenceDiagram
  autonumber
  participant B as Owner's browser
  participant E as Edge allow-list
  participant S as viafrei-database :8090
  participant DB as PostgreSQL

  B->>E: POST /login with the token
  E->>S: forwarded, X-Forwarded-For set
  S->>S: allow-list, Host and Origin checks
  S->>S: SHA-256 of token equals DB_OWNER_TOKEN_SHA256
  S-->>B: 303 to /, Set-Cookie __Host-vf_db
  B->>S: GET /confirm for action partitions, subject 30
  S->>S: session valid, action and subject valid
  S-->>B: confirm page with CSRF token and confirmation token
  B->>S: POST /action with csrf, action, subject, confirm
  S->>S: Origin, CSRF, confirmation bound to action and subject
  S->>S: confirmation not used before, mark it used
  S->>DB: select ensure_daily_partitions(30)
  S-->>B: 303 to /, notice "partitions 30 started"
  B->>S: GET /
  S-->>B: page with the action's result
```

Replaying step 9 with the same confirmation is refused with `403`, and so is a confirmation older than two minutes or one minted for another action or subject.

## Request limits

The interface sets a 10-second header timeout and a 30-second request timeout. `analyze` runs with a 10-minute statement timeout.
