# Deployment

This page shows **patterns**, not a description of any real installation. Every host name, address and namespace below is a placeholder; replace the values in angle brackets with your own.

The rules are the same everywhere:

1. Run **one** viafrei-database process per database, as a long-lived `serve`.
2. Every other workload **waits for `/ready`** on port 8080 before it starts.
3. Port **8080 is never routed** from outside; port **8090** (the interface) is reachable only through an allow-listing proxy.
4. Pin the image **by digest** and verify its signature first (see [[Releases and Images|Releases-and-Images]]).

```mermaid
flowchart TB
  subgraph net["Private network or namespace"]
    vdb["viafrei-database<br/>serve, 1 replica"]
    pg[("PostgreSQL 16<br/>+ PostGIS 3.4")]
    subgraph app["Each workload"]
      init["init: wait for /ready"]
      main["main container"]
      init --> main
    end
    sec[/"Secret: DATABASE_URL,<br/>role password files,<br/>owner token hash"/]
  end
  proxy["Reverse proxy or ingress<br/>allow-list"]
  owner["Owner"]
  sec --> vdb
  vdb -->|"migrate, partitions, roles"| pg
  init -->|":8080/ready"| vdb
  main -->|"own role"| pg
  owner --> proxy -->|":8090"| vdb
```

## The container

| Property | Value |
|---|---|
| Image | `ghcr.io/mavrovde/viafrei-database:<version>@sha256:<digest>` |
| Command | `serve` (the default) |
| User | uid/gid 10001, no capabilities needed |
| File system | Read-only root works; mount a small tmpfs at `/tmp` (`HOME` points there) |
| Ports | 8080 readiness (`/healthz`, `/ready`); 8090 interface, only when `DB_HOST` is set |
| Signals | `tini` is PID 1; `SIGTERM` closes both listeners and the pool |
| Liveness | `GET /healthz` on 8080 |
| Package managers | The base image's `npm` and `npx` are removed; the service runs no package manager |

Do **not** put a readiness probe on `/ready` for this container itself. A long first migration must not get the pod restarted or pulled out of service; the other workloads wait on `/ready` themselves.

## Environment

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | required | `postgresql://` URL of the database owner. The role must be able to run every migration and to `set log_statement` |
| `DB_MIGRATE_LOCK_ATTEMPTS` | 4 (`serve`), 1 (CLI) | Attempts per file when a migration hits a lock timeout (SQLSTATE 55P03) |
| `DB_MIGRATE_LOCK_PAUSE_S` | 20 | Pause between those attempts |
| `VF_DB_PARTITION_DAYS` | 30 (`serve`), 7 (CLI) | Days ahead that partitions are created |
| `VF_DB_PARTITIONS_EVERY_H` | 24 | How often `serve` re-runs partitions ensure |
| `VF_DB_RECHECK_S` | 30 | How often `serve` re-reads the ledger for `/ready` |
| `VF_DB_ROLE_DIR` | unset (step skipped) | Directory of mounted secret files, one per role, named exactly like the role |
| `VF_DB_BASELINE_DIR` | `/app/db/baseline` | The baseline directory |
| `VF_DB_MIGRATIONS_DIR` | `/app/db/migrations` | The migrations after the baseline |
| `VF_DB_ROLES_SQL_DIR` | `/app/db/roles` | The role-password SQL files |
| `VF_DB_PSQL` | `psql` | The `psql` binary (version 16) |
| `VF_DB_READY_PORT` / `VF_DB_HTTP_PORT` | 8080 / 8090 | The two ports; they must differ |
| `VF_DB_BIND` | `0.0.0.0` | Listen address |
| `DB_HOST` | unset (no interface) | The interface's host name; a `Host` that is neither this nor a loopback name (`localhost`, `127.0.0.1`, `::1`) gets 421 |
| `DB_ALLOW_CIDR` | empty (deny all) | CIDRs allowed to reach the interface |
| `DB_TRUSTED_PROXY_CIDR` | empty | Peers whose `X-Forwarded-For` is believed; must not overlap `DB_ALLOW_CIDR` |
| `DB_OWNER_TOKEN_SHA256` | unset (actions off) | SHA-256, lower-case hex, of the owner's sign-in token |
| `DB_SESSION_SECRET` | unset | At least 32 characters; signs the session cookie. Set together with the token hash, or not at all |

Generate the owner token and its hash, keep the token in a password manager, and deploy only the hash:

```bash
t="$(openssl rand -base64 32)"; printf '%s' "$t" | sha256sum | cut -c1-64
```

## Docker Compose pattern

A minimal stack: the database, viafrei-database, a one-shot waiter and an example workload that starts only after the schema is ready.

```yaml
services:
  db:
    image: postgis/postgis:16-3.4            # pin by digest
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_owner_password
    secrets: [pg_owner_password]
    volumes: [pgdata:/var/lib/postgresql/data]

  schema:
    image: ghcr.io/mavrovde/viafrei-database:<version>@sha256:<digest>
    command: ["serve"]
    environment:
      DATABASE_URL: postgresql://postgres:<owner password>@db:5432/postgres
      VF_DB_ROLE_DIR: /run/secrets/roles
      DB_HOST: db-admin.example.test
      DB_ALLOW_CIDR: "<your address>/32"
      DB_TRUSTED_PROXY_CIDR: "<proxy network>"
    volumes:
      - ./secrets/roles:/run/secrets/roles:ro   # files named viafrei_mcp, viafrei_ingestor, …
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    ports:
      - "127.0.0.1:8090:8090"                   # the interface, for a local reverse proxy only
    depends_on: [db]

  wait-for-schema:
    image: curlimages/curl:8.17.0              # pin by digest
    command: ["sh", "-c", "until curl -fsS http://schema:8080/ready; do sleep 2; done"]
    depends_on: [schema]

  example-workload:
    image: <your workload image>
    environment:
      DATABASE_URL: postgresql://viafrei_mcp:<role password>@db:5432/postgres
    depends_on:
      wait-for-schema:
        condition: service_completed_successfully

secrets:
  pg_owner_password:
    file: ./secrets/pg_owner_password

volumes:
  pgdata:
```

Notes:

- Port 8080 is not published; only services on the compose network reach it.
- Keep the real `DATABASE_URL` and role passwords out of the compose file, for example in an env file or your secret store. The values above are placeholders.
- `DB_HOST` and the allow-list are needed only if you want the interface. Leave `DB_HOST` unset to run readiness only.

## Kubernetes pattern

### The viafrei-database Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: viafrei-database, namespace: <namespace> }
spec:
  replicas: 1                 # one: the interface keeps sessions in the process
  strategy: { type: Recreate }
  selector: { matchLabels: { app: viafrei-database } }
  template:
    metadata: { labels: { app: viafrei-database } }
    spec:
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true, runAsUser: 10001, runAsGroup: 10001, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: viafrei-database
          image: ghcr.io/mavrovde/viafrei-database:<version>@sha256:<digest>
          args: ["serve"]
          ports:
            - { name: ready, containerPort: 8080 }
            - { name: http, containerPort: 8090 }
          env:
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: viafrei-database, key: database-url } }
            - { name: VF_DB_ROLE_DIR, value: /run/secrets/roles }
            - { name: DB_HOST, value: db-admin.example.test }
            - { name: DB_ALLOW_CIDR, value: "<your address>/32" }
            - { name: DB_TRUSTED_PROXY_CIDR, value: "<ingress pod CIDR>" }
            - name: DB_OWNER_TOKEN_SHA256
              valueFrom: { secretKeyRef: { name: viafrei-database, key: owner-token-sha256 } }
            - name: DB_SESSION_SECRET
              valueFrom: { secretKeyRef: { name: viafrei-database, key: session-secret } }
          livenessProbe: { httpGet: { path: /healthz, port: ready }, periodSeconds: 10 }
          # No readinessProbe on /ready: a long first migration must not get the pod killed.
          securityContext:
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
            capabilities: { drop: [ALL] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
            - { name: roles, mountPath: /run/secrets/roles, readOnly: true }
      volumes:
        - { name: tmp, emptyDir: { medium: Memory, sizeLimit: 64Mi } }
        - name: roles
          secret: { secretName: viafrei-database-roles, defaultMode: 0400 }
```

The role secret holds one key per role, named exactly like the role (`viafrei_mcp`, `viafrei_ingestor`, …), so that each becomes a file of that name.

### Two Services

Give the readiness port and the interface **separate** Services, so only the ingress ever routes the interface:

```yaml
apiVersion: v1
kind: Service
metadata: { name: viafrei-database, namespace: <namespace> }
spec:
  selector: { app: viafrei-database }
  ports: [{ name: ready, port: 8080, targetPort: ready }]
---
apiVersion: v1
kind: Service
metadata: { name: viafrei-database-http, namespace: <namespace> }
spec:
  selector: { app: viafrei-database }
  ports: [{ name: http, port: 8090, targetPort: http }]
```

### Every workload waits on `/ready`

```yaml
initContainers:
  - name: wait-for-schema
    image: curlimages/curl:8.17.0   # pin by digest
    command: ["sh", "-c", "until curl -fsS http://viafrei-database:8080/ready; do sleep 2; done"]
    securityContext: { runAsNonRoot: true, allowPrivilegeEscalation: false, capabilities: { drop: [ALL] } }
```

### NetworkPolicy

Admit the namespace's workloads to the readiness port only, and the ingress to the interface only:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: viafrei-database, namespace: <namespace> }
spec:
  podSelector: { matchLabels: { app: viafrei-database } }
  policyTypes: [Ingress]
  ingress:
    - from: [{ podSelector: {} }]
      ports: [{ port: 8080 }]
    - from: [{ namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: <ingress namespace> } } }]
      ports: [{ port: 8090 }]
```

Route the interface through your ingress with the **same allow-list at the edge**, so a refused address never reaches the pod. Never route port 8080.

## Replicas

Run **one** replica. Migrations alone would be safe with more (the advisory lock serialises them), but the interface keeps its sessions, its single-use confirmations and its sign-in rate limit in the process. `strategy: Recreate` stops a rollout from running two at once. A restart signs the owner out.

## Checking a deployment

| From | Request | Expect |
|---|---|---|
| Outside the allow-list | `GET /` on the interface host | `403`, empty body |
| An allowed address | `GET /` on the interface host | the diagnostics page |
| Outside the cluster or network | port 8080 | unreachable |
| Inside the cluster or network | `curl http://viafrei-database:8080/ready` | `READY <head>` |

## Upgrading and rolling back

- **Upgrade**: deploy the new digest. At boot it applies the new migrations under the advisory lock and becomes READY at the new head. Workloads that start later wait for that.
- **Roll back the image**: an older image serves a database a newer one migrated. The extra versions show as "ahead" and do not block READY, because migrations are additive.
- **Roll back a migration**: follow the file's `-- rollback:` note by hand, including the statement that deletes its ledger row. See [[Contributing a Migration|Contributing-a-Migration]].
