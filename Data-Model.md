# Data Model

This page describes the schema that the baseline (`db/baseline/0293_baseline.sql`) builds. It names the main tables only; the baseline itself is the complete and authoritative reference. Read it, or connect to a database built from it and ask the catalogue.

## Shape at a glance

| Item | In the baseline |
|---|---|
| Tables (not counting daily partitions) | 194 |
| Views | about 100 (79 of them `*_live` read views) |
| Tick tables on the daily partition schedule | 19 |
| Schemas | `public`, `control`, `ingestor`, `domains` |
| Extensions | `postgis`, `pg_trgm`, `pg_stat_statements` (plus `plpgsql`, which every database has) |

| Schema | What it holds |
|---|---|
| `public` | Almost all data: the domain tables, the tick tables, the `*_live` views, the run ledgers |
| `domains` | Domain tables that merge several sources, for example `domains.road_works`, `domains.speed_cameras`, `domains.route_recommendations` and the `domains.transit_*_odbl` family, each with a `*_merged` view |
| `ingestor` | The source registry and run ledger of the ingest workers: `ingestor.sources`, `ingestor.runs`, `ingestor.run_errors`, `ingestor.source_state`, `ingestor.units`, `ingestor.limit_claims` |
| `control` | Request budgets towards data publishers and their admission: `control.budgets`, `control.budget_state`, `control.callers`, `control.shares`, `control.usage`, `control.refusals` and more |

A database that already holds the PostGIS image's extras (for example `postgis_topology` or `postgis_tiger_geocoder` and their schemas) works too. The baseline's equivalence check proves that shape explicitly.

## The data domains

```mermaid
flowchart LR
  subgraph road["Roads"]
    r1["Motorway events"]
    r2["Roadworks and closures"]
    r3["City traffic and counts"]
  end
  subgraph pt["Public transport"]
    t1["GTFS timetable"]
    t2["Real-time delays"]
    t3["Alerts and stations"]
  end
  subgraph energy["Energy"]
    e1["Fuel prices"]
    e2["EV charging"]
  end
  park["Parking"]
  wx["Weather warnings"]
  places["Places, gazetteer, addresses"]
  reg["Attribution and licence register"]
  reg -.->|licence, attribution| road
  reg -.-> pt
  reg -.-> energy
  reg -.-> park
  reg -.-> wx
  reg -.-> places
```

| Domain | Main tables |
|---|---|
| Motorway events | `autobahn_roads`, `autobahn_events` (tick), `autobahn_event_texts`, `autobahn_jam_hours`, `motorway_summary` |
| Roadworks and closures | `road_events`, `road_event_locations`, `road_event_ticks` (tick), `road_event_twins`, `opendata_roadworks`, `hh_roadworks`, `bw_detours`, `domains.road_works` |
| Other road context | `city_traffic_segments`, `city_traffic_ticks` (tick), `traffic_count_sites`, `traffic_count_ticks` (tick), `los_sites`, `los_ticks` (tick), `lez_zones`, `road_weather_stations`, `speed_enforcement`, `tmc_locations` |
| Transit timetable (GTFS) | `feeds`, `stops`, `routes`, `trips`, `stop_times`, `gtfs_service_dates` |
| Transit real time | `transit_delays` (tick), `delfi_siri_et_calls` (tick), `delfi_siri_et_calls_latest`, `delfi_service_alerts`, and regional delay tables (`vbb_transit_delays`, `vrn_transit_delays`, `connect_transit_delays`, `vbn_siri_et_calls`, all ticks) |
| Stations and accessibility | `db_stations`, `db_station_boards`, `station_equipment`, `station_equipment_ticks` (tick), `station_accessibility`, `bfrk_stops`, `stop_access_odbl` |
| Fuel | `fuel_stations`, `fuel_products`, `fuel_prices` (tick), `fuel_price_latest` |
| Charging | `charging_sites`, `charging_points`, `charging_point_status` (tick), `hydrogen_stations` |
| Parking | `parking_facilities`, `parking_occupancy` (tick), `parking_occupancy_sid` (tick), `parking_sites`, `street_bays`, `street_bay_ticks` (tick) |
| Weather warnings | `weather_warnings`, `weather_warnings_en` |
| Places, gazetteer, addresses | `gazetteer_places`, `ags_regions`, `place_slugs`, `osm_addresses`, `osm_pois`, `osm_streets`, `osm_boundary_de` |
| Attribution and licence register | `feed_catalog`, `ingestor.sources`, the `attribution_id` column on many domain tables |
| Operations | `feed_runs`, `ingest_runs`, `deployments`, `partition_settings`, `partition_archives`, `tick_storage_days`, `runtime_config` and other service ledgers |

## Entity diagrams

Solid lines are foreign keys enforced by the schema. Dashed lines are joins by key that the schema does not enforce. Only the main columns are shown.

### Motorway events and roadworks

```mermaid
erDiagram
  autobahn_roads ||..o{ autobahn_events : "road"
  road_events ||--o{ road_event_locations : "road_event_id"
  road_events ||..o{ road_event_ticks : "source_id, publication_id"

  autobahn_roads {
    text road PK
    timestamptz first_seen_at
    timestamptz last_seen_at
  }
  autobahn_events {
    timestamptz observed_at
    text road
    text kind
    text ext_id
    int delay_s
    geography geom
  }
  road_events {
    bigint id PK
    text source_id UK
    text publication_id UK
    text feed_key
    int version
    text road_number
    geometry geom
    timestamptz feed_ts
    timestamptz closed_at
  }
  road_event_locations {
    bigint road_event_id PK, FK
    int seq PK
    text road_number
    geometry geom
  }
  road_event_ticks {
    timestamptz observed_at
    timestamptz feed_ts
    text source_id
    text publication_id
    jsonb payload
  }
```

### Public transport

```mermaid
erDiagram
  feeds ||..o{ stops : "gtfs_feed_key"
  feeds ||..o{ trips : "gtfs_feed_key"
  routes ||..o{ trips : "gtfs_feed_key, route_id"
  trips ||..o{ stop_times : "gtfs_feed_key, trip_id"
  stops ||..o{ stop_times : "gtfs_feed_key, stop_id"
  trips ||..o{ gtfs_service_dates : "gtfs_feed_key, service_id"
  trips ||..o{ transit_delays : "trip_id"

  feeds {
    bigint id PK
    smallint gtfs_feed_key
    text provider
    text feed_version
    boolean active
  }
  stops {
    smallint gtfs_feed_key PK
    text id PK
    text name
    text parent_id
    geography geom
  }
  routes {
    smallint gtfs_feed_key PK
    text id PK
    int route_type
    text short_name
  }
  trips {
    smallint gtfs_feed_key PK
    text id PK
    text route_id
    text service_id
    bigint loaded_run_id
  }
  stop_times {
    smallint gtfs_feed_key PK
    text trip_id PK
    int stop_sequence PK
    text stop_id
    interval arrival
    interval departure
  }
  gtfs_service_dates {
    smallint gtfs_feed_key PK
    text service_id PK
    date service_date PK
  }
  transit_delays {
    timestamptz observed_at
    timestamptz feed_ts
    text trip_id
    text stop_id
    int delay_s
  }
```

The static timetable tables are keyed on `gtfs_feed_key` (one stable key per timetable provider). `trips.loaded_run_id` records which load wrote a trip.

### Fuel and charging

```mermaid
erDiagram
  fuel_stations ||..o{ fuel_prices : "station_id"
  fuel_products ||--o{ fuel_prices : "product"
  fuel_stations ||--o{ fuel_price_latest : "station_id"
  fuel_products ||--o{ fuel_price_latest : "product"
  charging_sites ||--o{ charging_points : "source_feed, site_id"
  charging_points ||..o{ charging_point_status : "evse_id"

  fuel_stations {
    text id PK
    text brand
    text postcode
    geography geom
  }
  fuel_products {
    text code PK
    text label
    text unit
  }
  fuel_prices {
    text station_id PK
    text product PK, FK
    timestamptz observed_at PK
    numeric price
  }
  fuel_price_latest {
    text station_id PK, FK
    text product PK, FK
    numeric price
    timestamptz observed_at
  }
  charging_sites {
    text source_feed PK
    text site_id PK
    text operator
    geography geom
  }
  charging_points {
    text source_feed PK
    text point_key PK
    text site_id FK
    text evse_id
    numeric max_power_kw
    numeric price_per_kwh
  }
  charging_point_status {
    timestamptz observed_at
    text evse_id
    text source_feed
    text status
  }
```

### Parking, weather and places

```mermaid
erDiagram
  parking_facilities ||..o{ parking_occupancy : "facility_id"
  ags_regions ||--o{ ags_regions : "parent_ags"
  ags_regions ||..o| place_slugs : "ags"

  parking_facilities {
    bigint id PK
    text source_feed UK
    text external_id UK
    text kind
    int capacity_total
    geography geom
    text attribution_id
  }
  parking_occupancy {
    bigint facility_id PK
    timestamptz observed_at PK
    int spaces_free
    numeric occupancy_pct
  }
  weather_warnings {
    bigint id PK
    text identifier
    text warncell_id
    int version
    smallint level
    timestamptz valid_from
    timestamptz valid_to
    geography area
  }
  ags_regions {
    text ags PK
    text level
    text name
    text parent_ags FK
  }
  place_slugs {
    text ags PK
    text slug UK
  }
  gazetteer_places {
    bigint id PK
    text kind
    text name
    text name_norm
    geography geom
  }
  osm_addresses {
    bigint id PK
    text street
    text house_number
    text postcode
    geography geom
  }
```

### The attribution and licence register

Every source carries its licence and attribution in the database, next to the data:

- `feed_catalog` (primary key `feed_key`): one row per feed, with `provider`, `licence_id`, `licence_label`, `attribution`, `cadence_s` and `enabled`.
- `ingestor.sources` (primary key `id`): the ingest workers' registry, with `publisher`, `licence_id`, `licence_url`, `attribution` and `trust`.
- Several domain tables (for example `parking_facilities` and `hydrogen_stations`) carry an `attribution_id` column, so each row can be credited to its publisher.

## Reference tables and tick tables

The schema has two kinds of table, and they behave differently.

| | Reference (current-state) tables | Tick tables |
|---|---|---|
| Examples | `fuel_stations`, `charging_sites`, `stops`, `parking_facilities`, `road_events` | `fuel_prices`, `charging_point_status`, `parking_occupancy`, `transit_delays`, `autobahn_events` |
| Writes | Upserted: a row is updated in place | **Append-only**: one row per observation, never updated |
| Lifecycle columns | `first_seen_at`, `last_seen_at`, `closed_at`, often `deleted_at` / `deleted_reason` / `deleted_run_id` | none: a tick is a fact about one moment |
| Provenance | `source_feed`, `source_publisher`, `source_run_id`, `provider_updated_at` | `source_run_id`, often `feed_ts` |
| Partitioning | none | by day on `observed_at` (see [[Partitioning|Partitioning]]) |
| Typical index | GiST on `geom`, often partial (`where closed_at is null`) | BRIN on `observed_at`, B-tree on `(key, observed_at desc)` |

Two patterns sit between the two:

- **"Latest" tables** keep the newest value beside the history, so a "now" question does not scan ticks: `fuel_price_latest`, `delfi_siri_et_calls_latest`, `traffic_count_latest`.
- **`*_live` views** (for example `fuel_stations_live`, `stops_live`, `parking_occupancy_live`, `weather_warnings_area_live`) are what most readers query. The read-only roles are mostly granted these views rather than the underlying tables.

## Conventions

### Time

- **`timestamptz` only, stored in UTC.** The baseline contains no `timestamp without time zone` column. Every service role has `TimeZone` set to `UTC` in this database.
- **Europe/Berlin is for rendering**, and for the few functions where a local calendar day matters, which convert explicitly with `at time zone 'Europe/Berlin'`.
- **Two clocks per tick.** `observed_at` is when we observed it; where the feed carries its own timestamp it is kept verbatim in `feed_ts`.

### Money

Prices are `numeric(6,3)`, never a float: `fuel_prices.price`, `fuel_price_latest.price` and `charging_points.price_per_kwh`. Other measures use `numeric` with a fitting precision (for example `occupancy_pct numeric(5,2)`, `max_power_kw numeric(7,2)`).

### Identifiers

Provider identifiers are `text` (`fuel_stations.id`, `stops.id`, `charging_points.evse_id`). Our own surrogate keys are `bigint`. Table names are plural snake_case.

### Geometry and indexing

| Use | Type |
|---|---|
| Points: stops, stations, sites, places, addresses | `geography(Point,4326)` |
| Event and roadworks geometry of any shape | `geometry(Geometry,4326)` |
| Weather warning areas | `geography(MultiPolygon,4326)` |
| Street line work for map tiles | `geometry(LineString,25832)` (ETRS89 / UTM zone 32N, metric) |

Indexing patterns you will find throughout:

- **GiST** on every geometry or geography column that is searched by distance or area, for example `stops_geom_gist`, `fuel_stations_geom_gist`, `weather_warnings_area_gist`. Many are partial, covering open rows only: `charging_sites_geom_gist ... where closed_at is null`.
- **BRIN** on `observed_at` of the tick tables, for example `fuel_prices_brin`, `transit_delays_brin`. `ensure_daily_partitions` sets the BRIN indexes of new partitions to summarise automatically (`tick_brin_autosummarize`).
- **B-tree on `(key, observed_at desc)`** for "the newest ticks of one thing", for example `transit_delays_trip (trip_id, observed_at desc)` and `autobahn_events_road (road, observed_at desc)`.
- **Trigram GIN** (`pg_trgm`) for fuzzy name search, for example `stops_name_trgm`, `gazetteer_places_name_trgm`.
