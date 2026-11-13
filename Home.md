# ViaFrei Database

**viafrei-database** is the schema of [ViaFrei](https://viafrei.de), *The German Real-Time Mobility Context Platform for AI*, together with the one small service that owns it.

ViaFrei gives AI assistants a live, Germany-wide picture of mobility: motorway traffic and closures, roadworks, public transport and its delays, fuel prices, EV charging, parking, weather warnings, and places and addresses. All of it comes from open data. Every real-time reading ("tick") is kept as history, so a question can be about *now* and about *how it has been*.

All of that lives in **PostgreSQL 16 with PostGIS 3.4**. This repository holds:

- the **schema**: a frozen baseline plus the migrations that follow it;
- a **container image** that applies them, keeps the tick tables' daily partitions ahead of time, gives the service roles their passwords and tells every other workload when the schema is ready;
- an optional, owner-only **diagnostics page** with four safe actions.

```
docker run --rm -e DATABASE_URL=postgresql://… ghcr.io/mavrovde/viafrei-database migrate
```

## Who this wiki is for

- **Engineers who run the database.** Start with [[Architecture|Architecture]] and [[Deployment|Deployment]].
- **Engineers who change the schema.** Read [[Migrations and the Baseline|Migrations-and-the-Baseline]], then [[Contributing a Migration|Contributing-a-Migration]].
- **Engineers who read the data.** The [[Data Model|Data-Model]] and [[Roles and Access|Roles-and-Access]] pages say what is stored, where, and who may read it.
- **Anyone who wants to verify a release.** See [[Releases and Images|Releases-and-Images]].

## Why one service owns the schema

A schema shared by several services needs one owner. Otherwise each service migrates on its own start, races the others, and finds out at runtime that a column is missing. Here the database has its own release, its own image and its own readiness answer:

| Promise | How it is kept |
|---|---|
| One migrator | A PostgreSQL advisory lock: only one migrate runs at a time, even when replicas start together |
| One ledger | `schema_migrations` records version, name and SHA-256 of every applied file. An edited file stops the run |
| One readiness answer | `GET /ready` says `READY <head>` only when every migration is applied with equal checksums, the partitions are in place and the role passwords are set |

## Map of this wiki

```mermaid
flowchart LR
  Home["Home"] --> Arch["Architecture"]
  Home --> Mig["Migrations and the Baseline"]
  Home --> DM["Data Model"]
  Arch --> Dep["Deployment"]
  Arch --> Diag["Diagnostics and Actions"]
  Mig --> Contrib["Contributing a Migration"]
  DM --> Part["Partitioning"]
  DM --> Roles["Roles and Access"]
  Dep --> Rel["Releases and Images"]
  Rel --> Test["Testing and Checks"]
  Arch --> FAQ["FAQ and Troubleshooting"]
```

| Page | What it covers |
|---|---|
| [[Architecture|Architecture]] | The one service, its two ports, the boot sequence and its state machine |
| [[Migrations and the Baseline|Migrations-and-the-Baseline]] | The ledger, the advisory lock, transactions, the baseline and `ledger-compare` |
| [[Data Model|Data-Model]] | The data domains, the main tables, reference vs tick tables, time, money and geometry |
| [[Partitioning|Partitioning]] | Daily partitions of the tick tables, the window, `partitions ensure` and `check` |
| [[Roles and Access|Roles-and-Access]] | The service roles, read-only vs owner, how passwords arrive |
| [[Diagnostics and Actions|Diagnostics-and-Actions]] | The interface on port 8090, the four safe actions and its security model |
| [[Deployment|Deployment]] | Compose and Kubernetes patterns, waiting on `/ready`, NetworkPolicy |
| [[Releases and Images|Releases-and-Images]] | The confirmed-release rule, image tags and how to verify a signature |
| [[Testing and Checks|Testing-and-Checks]] | Unit, integration, lint, mutation, image smoke and the security scans |
| [[Contributing a Migration|Contributing-a-Migration]] | Step by step, with a checklist |
| [[FAQ and Troubleshooting|FAQ-and-Troubleshooting]] | NOT READY reasons, checksum mismatches, partial ledgers and more |

## The ViaFrei projects

| Repository | Area |
|---|---|
| [viafrei-mcp](https://github.com/mavrovde/viafrei-mcp) | The stdio bridge to the hosted MCP server, `mcp.viafrei.de` |
| [viafrei-web](https://github.com/mavrovde/viafrei-web) | The website, [viafrei.de](https://viafrei.de) |
| [viafrei-api](https://github.com/mavrovde/viafrei-api) | The REST API's contract and server |
| **viafrei-database** | The schema, its migrations and the service that owns them |

## Licence

The code and the schema are [Apache-2.0](https://github.com/mavrovde/viafrei-database/blob/main/LICENSE). Data you load into the schema keeps its publisher's licence; see the repository's [NOTICE](https://github.com/mavrovde/viafrei-database/blob/main/NOTICE).
