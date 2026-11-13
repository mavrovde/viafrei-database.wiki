# Partitioning

Every real-time reading is kept as history, and that history is by far the largest part of the database. It lives in **tick tables**: append-only tables, partitioned **by day** on `observed_at`.

## The tick tables

A table is on the daily schedule when it is range-partitioned on the single column `observed_at` in the `public` schema. The baseline has 19:

| Domain | Tick tables |
|---|---|
| Roads | `autobahn_events`, `road_event_ticks`, `city_traffic_ticks`, `traffic_count_ticks`, `los_ticks` |
| Public transport | `transit_delays`, `delfi_siri_et_calls`, `vbb_transit_delays`, `vrn_transit_delays`, `connect_transit_delays`, `vbn_siri_et_calls`, `station_equipment_ticks`, `db_facility_ticks` |
| Fuel and charging | `fuel_prices`, `charging_point_status` |
| Parking and sharing | `parking_occupancy`, `parking_occupancy_sid`, `street_bay_ticks`, `gbfs_station_status` |

`partition_settings.min_daily_tables` holds the expected floor of tick tables (19 in the baseline). One other partitioned table, `ops_rollup_feed`, is partitioned by list on `bucket_day` and is not on this schedule.

## One partition per day

Each daily partition is named `<table>_YYYYMMDD` and holds the range `[day, day + 1)`. The function `ensure_daily_partitions(days_ahead)` keeps a window of them in place:

- from **3 days back** (a fixed constant in the function)
- through **today + N** (`days_ahead`).

```mermaid
flowchart LR
  late["tick before the oldest<br/>partition: refused"]:::out
  dm3["today − 3"] --> dm2["today − 2"] --> dm1["today − 1"] --> d0["today"] --> dp1["tomorrow"] --> dots["…"] --> dpn["today + N"]
  early["tick after the newest<br/>partition: refused"]:::out
  late -.-> dm3
  dpn -.-> early
  classDef out fill:#fdd,stroke:#c33
```

The service runs it with **N = 30** at boot and then every `VF_DB_PARTITIONS_EVERY_H` hours (24 by default). A one-off `partitions ensure` on the command line uses **N = 7** unless `--days N` says otherwise (at most 400).

The day boundaries are `current_date + i` cast to `timestamptz`, so they fall at midnight in the `TimeZone` of the session that runs the function.

### What the function does

For every tick table it finds, and for each day in the window:

1. if the partition does not exist, create it as `like <parent> including all excluding indexes excluding statistics`;
2. attach it to the parent `for values from (day) to (day + 1)`; PostgreSQL then creates the parent's partitioned indexes on it;
3. set its BRIN indexes to summarise automatically.

It is idempotent: existing partitions are left alone, and it reports how many it created. It **never drops** a partition.

It also refuses to run on a schema it does not trust:

- no row in `partition_settings`: it raises, rather than guessing the floor;
- fewer tick tables than `min_daily_tables`: one has left the schedule (renamed, un-partitioned, or re-keyed), and it raises;
- a range-partitioned table in the schema that is **not** keyed on `observed_at`: it would get no partitions and its first insert would fail, so the function raises and names it.

## No default partition, on purpose

The tick tables have **no default partition**. A tick whose `observed_at` falls outside the covered days is **refused** with an error, instead of being parked silently in a catch-all partition that nobody looks at. Coverage is the guard:

- `check` fails unless **today and tomorrow** are covered on every tick table;
- `/ready` is not READY until the boot's `partitions ensure` succeeded, and it stays READY only while the most recent ensure succeeded: a scheduled or owner-started ensure that fails clears `/ready`, and the next one that succeeds restores it;
- if a default partition does exist (for example one created by hand), `check` and the diagnostics page report it as a warning, with an estimate of the rows it holds.

## `partitions ensure`

```bash
viafrei-db partitions ensure            # today − 3 .. today + 7
viafrei-db partitions ensure --days 30  # today − 3 .. today + 30
```

In the container:

```bash
docker run --rm -e DATABASE_URL=postgresql://… ghcr.io/mavrovde/viafrei-database:<version> partitions ensure --days 30
```

It is also one of the four [[safe actions|Diagnostics-and-Actions]] on the interface, with the number of days as its subject.

## `check`

`check` is read-only. It passes when:

- the schema is at head (every migration applied, checksums equal);
- the function `ensure_daily_partitions` exists;
- at least one tick table was found ("a check over nothing is not a pass");
- every tick table has a partition for now and for tomorrow.

Warnings (not failures): a ledger that holds versions newer than the image, a default partition, rows in a default partition.

## Retention

This service creates partitions and never removes them. **Retention is the operator's decision**, made outside this service, because how much history to keep depends on disk, on the licence of each source and on what you want to answer.

A typical retention job detaches and archives old daily partitions, then drops them. The schema offers two ledgers for such a job:

- `partition_archives` records an archived partition: `table_name`, `day`, `path`, `bytes`, `rows`, `sha256`, `dumped_at`, `dropped_at`, `restored_at`;
- `tick_storage_days` records the size of each tick table per day (`table_name`, `day`, `bytes`, `measured_at`).

Keep at least the three days behind today that `ensure_daily_partitions` recreates, or it will create them again, empty.

## Seeing the window

The [[diagnostics page|Diagnostics-and-Actions]] and `viafrei-db status` show, per tick table: the number of daily partitions, the oldest and newest bound, whether now and tomorrow are covered, and whether a default partition exists and holds rows.
