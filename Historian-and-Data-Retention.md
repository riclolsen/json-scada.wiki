# Historian and Data Retention

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [bin/README.md](https://github.com/riclolsen/json-scada/blob/master/bin/README.md)
- [conf-templates/pg_hba.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/pg_hba.conf)
- [conf-templates/postgresql.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/postgresql.conf)
- [conf-templates/supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/supervisord.conf)
- [demo-docker/mongo_seed/files/demo_process_instances.json](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_process_instances.json)
- [platform-windows/postgresql-create_service.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/postgresql-create_service.bat)
- [sql/README.md](https://github.com/riclolsen/json-scada/blob/master/sql/README.md)
- [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql)

</details>



This section documents the JSON-SCADA historian subsystem, which utilizes a hybrid storage architecture: MongoDB for high-frequency real-time updates, calculations, and state machine processing, paired with PostgreSQL and TimescaleDB for long-term historical storage, data retention, reporting, and Grafana visualization.

Sources: [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql), [sql/README.md](https://github.com/riclolsen/json-scada/blob/master/sql/README.md)

---

## Historian Architecture and Data Flow

The historian subsystem is driven by the `cs_data_processor` service alongside the calculation engine. These services monitor MongoDB collections and selectively archive streaming data into PostgreSQL via batch SQL files.

### Data Flow Diagram

The following diagram illustrates how data flows from protocol drivers and the calculations engine through the MongoDB central bus into the TimescaleDB historian, bridging natural language concepts to concrete code entities.

**Historian Data Pipeline**
```mermaid
graph TD
    subgraph "Data_Sources" ["Data Sources"]
        PD["Protocol Drivers"]
        CE["calculations"]
    end

    subgraph "MongoDB_Bus" ["MongoDB Central Data Bus"]
        RTD[("realtimeData Collection")]
    end

    subgraph "Processing_Layer" ["Processing Layer"]
        CSDP["cs_data_processor.js"]
        BATCH_HIST["pg_hist_*.sql"]
        BATCH_RT["pg_rtdata_*.sql"]
    end

    subgraph "PostgreSQL_Historian" ["PostgreSQL/TimescaleDB Historian"]
        HIST[("hist Hypertable")]
        RT_SNAP[("realtime_data Table")]
        P_SQL["process_pg_sql Loader"]
    end

    PD -->|"update sourceDataUpdate"| RTD
    CE -->|"update sourceDataUpdate"| RTD
    RTD -.->|"Change Stream Watch"| CSDP
    CSDP -->|"Write SQL Batch"| BATCH_HIST
    CSDP -->|"Write SQL Batch"| BATCH_RT
    BATCH_HIST -->|"psql execution"| P_SQL
    P_SQL -->|"Insert"| HIST
    BATCH_RT -->|"Upsert"| RT_SNAP
```

Sources: [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql), [sql/README.md](https://github.com/riclolsen/json-scada/blob/master/sql/README.md), [conf-templates/supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/supervisord.conf)

---

## PostgreSQL and TimescaleDB Schema

The historian uses a structured schema optimized for high-throughput time-series data using the TimescaleDB extension ([sql/create_tables.sql:27](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L27)).

### 1. The `hist` Hypertable
The `hist` table stores the actual historical time-series events ([sql/create_tables.sql:40-48](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L40-L48)). It is converted into a TimescaleDB hypertable partitioned by the `time_tag` field ([sql/create_tables.sql:60](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L60)).

| Field | Type | Description |
| :--- | :--- | :--- |
| `tag` | `text` | Unique string identifier for the point ([sql/create_tables.sql:41](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L41)). |
| `time_tag` | `TIMESTAMPTZ(3)` | Server-side reception timestamp ([sql/create_tables.sql:42](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L42)). |
| `value` | `float` | Numerical value of the point ([sql/create_tables.sql:43](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L43)). |
| `value_json` | `jsonb` | Structured value as JSON ([sql/create_tables.sql:44](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L44)). |
| `time_tag_at_source` | `TIMESTAMPTZ(3)` | Original field timestamp ([sql/create_tables.sql:45](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L45)). |
| `flags` | `bit(8)` | Quality and bit mask flags ([sql/create_tables.sql:46](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L46)). |

Sources: [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql)

### 2. The `realtime_data` Table
This table stores mirrored snapshots of the MongoDB `realtimeData` collection within PostgreSQL ([sql/create_tables.sql:67-72](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L67-L72)), facilitating SQL joins between historical values and tag metadata.

Sources: [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql), [sql/README.md](https://github.com/riclolsen/json-scada/blob/master/sql/README.md)

---

## Data Retention, Dead-Band, and Archiving Logic

### Retention Policies
Retention policies are enforced via TimescaleDB automated chunk dropping policies. For example, history older than 45 days is automatically purged using TimescaleDB retention functions ([sql/create_tables.sql:64](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L64)):
```sql
SELECT add_retention_policy('hist', INTERVAL '45 days');
```

### Dead-Band Logic and Archiving Criteria
The `cs_data_processor` service determines whether an incoming point change should be archived based on configuration thresholds:
1. **Historian Dead-Band**: Analog points are filtered so that minor fluctuations below a configured absolute difference from the last archived value do not generate historian records.
2. **Historian Period (Integrity)**: Forces an archive entry every configured interval (e.g., integrity scans) regardless of value variation to ensure time-series continuity ([sql/create_tables.sql:57](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L57)).

Sources: [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql), [sql/README.md](https://github.com/riclolsen/json-scada/blob/master/sql/README.md)

---

## SQL Batch Processing via File Queues

To reduce lock contention on the database engine and prevent blocking real-time processing threads, `cs_data_processor` writes SQL batch files (`pg_hist_*.sql` and `pg_rtdata_*.sql`) directly into the `sql/` directory ([sql/README.md:3](https://github.com/riclolsen/json-scada/blob/master/sql/README.md#L3)).

- **Loader Services**: The Node.js loader service (`src/process_pg_sql`) processes these files asynchronously, executing them against PostgreSQL via `psql` and deleting them upon successful ingestion ([sql/README.md:5-7](https://github.com/riclolsen/json-scada/blob/master/sql/README.md#L5-L7)).
- **Connection Failover**: If database connectivity is interrupted, SQL files accumulate in the folder and are automatically uploaded once connection is restored ([sql/README.md:7](https://github.com/riclolsen/json-scada/blob/master/sql/README.md#L7)).

Sources: [sql/README.md](https://github.com/riclolsen/json-scada/blob/master/sql/README.md), [conf-templates/postgresql.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/postgresql.conf)

---

## Calculations Engine Integration

The calculation engine service (`calculations`) executes periodic formulas defined in the database configuration, publishing evaluated results back into the MongoDB central bus ([demo-docker/mongo_seed/files/demo_process_instances.json:2](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_process_instances.json#L2)). These derived metrics participate in the same data change stream pipeline, allowing them to be automatically ingested into the TimescaleDB historian.

Sources: [demo-docker/mongo_seed/files/demo_process_instances.json](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_process_instances.json), [conf-templates/supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/supervisord.conf)

---

## Visualization Views and Grafana Integration

PostgreSQL database views abstract underlying tables into standardized formats for Grafana and other reporting tools ([sql/create_tables.sql:82-103](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L82-L103)).

- **`grafana_hist` View**: Maps `time_tag` to time and `tag` to metric for standard time-series graphing ([sql/create_tables.sql:82-90](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L82-L90)).
- **`grafana_realtime` View**: Joins real-time snapshots with point metadata to expose current states, descriptions, and groupings ([sql/create_tables.sql:93-103](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L93-L103)).
- **Dedicated Access Roles**: Dedicated database users such as `grafana` are provisioned with select-only permissions on these views ([sql/create_tables.sql:106-112](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L106-L112)).

Sources: [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql)

---

## Code-to-System Mapping

The following diagram maps specific code modules and service files to their operational roles within the historian and retention architecture.

**Historian Component Entity Mapping**
```mermaid
classDiagram
    class cs_data_processor_js {
        +processSqlAndMongoHistUpdates()
        +processRtDataMongoUpdates()
    }
    class process_pg_sql {
        +runQueueIngest()
    }
    class CalculationsService {
        +calculations
    }
    class TimescaleDBStorage {
        +hist
        +realtime_data
        +grafana_hist
        +grafana_realtime
    }

    cs_data_processor_js --> TimescaleDBStorage : "writes batch sql files"
    process_pg_sql --> TimescaleDBStorage : "executes sql files / psql"
    CalculationsService --> cs_data_processor_js : "triggers via sourceDataUpdate"
    TimescaleDBStorage --> CalculationsService : "reads/writes tag states"
```

Sources: [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql), [sql/README.md](https://github.com/riclolsen/json-scada/blob/master/sql/README.md), [conf-templates/supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/supervisord.conf)

---
