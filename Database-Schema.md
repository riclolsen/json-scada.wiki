# Database Schema

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [bin/README.md](https://github.com/riclolsen/json-scada/blob/master/bin/README.md)
- [docs/schema.md](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md)
- [sql/README.md](https://github.com/riclolsen/json-scada/blob/master/sql/README.md)
- [sql/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql)
- [src/mcp-json-scada-db/.skills/schema.md](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/.skills/schema.md)

</details>



## Purpose and Scope

This page details the database schemas utilized across the JSON-SCADA platform, covering MongoDB collections (such as `realtimeData`, `commandsQueue`, `soeData`, `alarmsData`, and `secEvents`), document validation rules, indexing strategies, BSON conventions, and the PostgreSQL/TimescaleDB relational and time-series tables (`hist`, `realtime_data`) [docs/schema.md:1-50](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L1-L50) [sql/create_tables.sql:1-116](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L1-L116).

Sources: [docs/schema.md:1-50](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L1-L50), [sql/create_tables.sql:1-116](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L1-L116)

---

## 1. MongoDB Architecture and Collections

MongoDB acts as the primary operational store for real-time point data, protocol and process configuration, command queues, sequence-of-events (SOE), alarms, security events, CIM-EMS network model revisions, and user access control records [docs/schema.md:3-19](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L3-L19).

Collections, schema validation rules, and indexes are initialized by `mongo_seed/b_create-db.js`, which serves as the authoritative definition [docs/schema.md:21](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L21). Collections enforcing strict validation (`validationLevel: "strict"`, `validationAction: "error"`) reject non-compliant writes at the database engine level [docs/schema.md:25-27](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L25-L27) [docs/schema.md:45](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L45).

### 1.1 Core Collection Catalog

| Collection | Type / Retention | Validation | Documented Indexes | Purpose |
|---|---|---|---|---|
| `realtimeData` | Normal | None (Mongoose model in `server_realtime_auth`) | Unique `tagIndex` on `tag`; connection/address combination; `group1 + group2`; `invalid + alarmed` | Point information, tag names, point attributes, and real-time values [docs/schema.md:5](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L5) [docs/schema.md:25](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L25). |
| `protocolDriverInstances` | Normal | Strict `$jsonSchema` | Unique `protocolDriver + protocolDriverInstanceNumber` | Configuration of protocol driver instances [docs/schema.md:6](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L6) [docs/schema.md:26](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L26). |
| `protocolConnections` | Normal | Strict `$jsonSchema` | Unique `protocolConnectionNumber` | Configuration of protocol connections [docs/schema.md:7](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L7) [docs/schema.md:27](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L27). |
| `processInstances` | Normal | Strict `$jsonSchema` | Unique `processName + processInstanceNumber` | Configuration and runtime info for process instances [docs/schema.md:12](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L12) [docs/schema.md:28](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L28). |
| `commandsQueue` | Normal; no automatic expiry | None | None (watched by change streams) | Queue for outgoing/incoming control commands [docs/schema.md:8](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L8) [docs/schema.md:29](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L29). |
| `soeData` | Normal; retention governed by `soeRetentionDays` (default 60 days) | None | `timeTag`, `timeTagAtSource`, `group1`, `ack` | Sequence of Events data [docs/schema.md:9](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L9) [docs/schema.md:30](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L30). |
| `alarmsData` | Normal; retention governed by `alarmsRetentionDays` (default 60 days) | None | `timeTag`, `pointKey + active`, `ack + timeTag`, `active + timeTag`, `group1` | Active and historical alarm list [docs/schema.md:10](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L10) [docs/schema.md:31](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L31). |
| `secEvents` | Normal; retention governed by `secEventsRetentionDays` (default 60 days) | None | `timeTag`, `severityLevel + timeTag`, `kind + timeTag`, `protocolConnectionNumber + timeTag` | Cyber-security events reported by protocol drivers [docs/schema.md:11](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L11) [docs/schema.md:32](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L32). |
| `hist` | MongoDB time series (`timeField: timeTag`, `metaField: tag`, 1-hour buckets); TTL expiry = `histRetentionDays` (60) | None | None created by seed | Secondary MongoDB time-series historian [docs/schema.md:13](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L13) [docs/schema.md:33](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L33). |
| `users` | Normal | Mongoose model (`server_realtime_auth`) | Unique `username` (`userNameIndex`) | User accounts [docs/schema.md:14](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L14) [docs/schema.md:34](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L34). |
| `roles` | Normal | Mongoose model | Unique `name` (`roleNameIndex`) | RBAC roles (rights and group filters) [docs/schema.md:15](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L15) [docs/schema.md:35](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L35). |
| `userActions` | Normal; no automatic expiry | Mongoose model | `timeTag` (`actionsTimeTagIndex`) | Audit log of user actions [docs/schema.md:16](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L16) [docs/schema.md:36](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L36). |
| `cimModels`, `cimMeasurementBindings`, `cimRuns`, `cimContingencyLists`, `cimStudyRequests`, `cimArtifacts` | Normal / GridFS (`cimArtifacts`) | None | `modelId + revision`, `modelId + bindingRevision + cimMeasurementMrid`, `connectionNumber + kind + runId`, `listId`, `status + createdAt` | CIM-EMS network model revisions, measurement bindings, study runs, contingency lists, study requests, and GridFS artifacts [docs/schema.md:17](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L17) [docs/schema.md:37-41](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L37-L41). |
| `systemSettings` | Normal | None | None (`key` field distinguishes documents) | Runtime toggles (`global`) and MCP server settings, created on demand by `server_realtime_auth` [docs/schema.md:18](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L18) [docs/schema.md:42](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L42). |
| `replicationPointRevisions`, `replicationUdpReceipts`, `replicationSourcePoints`, `backfillData` | Normal / Time Series (`backfillData`) | None | Maintained by `mongowr` / `mongofw` replication modules | One-way replication bookkeeping and backfill buffers [docs/schema.md:19](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L19) [docs/schema.md:43](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L43). |

Sources: [docs/schema.md:3-44](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L3-L44)

### 1.2 BSON Data Types and Serialization Rules

* **Numeric Fields:** All numeric values in the MongoDB schema are recorded as BSON Doubles (64-bit floating-point). When updating numbers manually via MongoDB shell or JavaScript runtimes, ensure values are explicitly instantiated as BSON Doubles (e.g., using `new Double(...)`), as C#/.NET Core and other strict protocol drivers depend on exact BSON type matching [docs/schema.md:47-48](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L47-L48) [src/cs_data_processor/cs_data_processor.js:38](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L38).
* **Strings and Dates:** All string parameters are UTF-8 encoded, and timestamps are stored as MongoDB BSON Dates in UTC [docs/schema.md:49](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L49) [src/mcp-json-scada-db/.skills/schema.md:46-48](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/.skills/schema.md#L46-L48).

Sources: [docs/schema.md:47-49](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L47-L49) [src/mcp-json-scada-db/.skills/schema.md:46-48](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/.skills/schema.md#L46-L48) [src/cs_data_processor/cs_data_processor.js:38](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L38)

---

## 2. The `realtimeData` Schema and Point Model

The `realtimeData` collection holds point definitions, quality flags, limits, configuration attributes, and the current real-time value [docs/schema.md:5](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L5) [src/cs_data_processor/cs_data_processor.js:100-112](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L100-L112).

Title: "TagModelMapping"
```mermaid
flowchart TD
    TagModelDef["TagModel<br/>src/server_realtime_auth/app/models/tag.model.js"] -->|"binds collection"| RealtimeStore["realtimeData Collection"]
    SeedScript["Seed Script<br/>mongo_seed/b_create-db.js"] -->|"creates schema and indexes"| RealtimeStore
    PointAttributes["Point Attributes<br/>tag, value, invalid, alarmed"] -->|"stored as BSON Double"| RealtimeStore
```

Sources: [docs/schema.md:5-25](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L5-L25) [src/mcp-json-scada-db/.skills/schema.md:5-25](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/.skills/schema.md#L5-L25)

---

## 3. PostgreSQL and TimescaleDB Historian Schema

While MongoDB maintains operational history (`hist`), PostgreSQL with TimescaleDB serves as the primary high-performance historian [docs/schema.md:13](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L13) [sql/create_tables.sql:40-64](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L40-L64).

### 3.1 Relational and Hypertable Definitions

The primary historian tables defined in `sql/create_tables.sql` include:

* **`hist` Table (Hypertable):** Partitioned by day on `time_tag` using TimescaleDB (`create_hypertable`), with an automated retention policy (`add_retention_policy('hist', INTERVAL '45 days')`) [sql/create_tables.sql:40-64](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L40-L64).
  * `tag` (`text`, NOT NULL) - String key for the point [sql/create_tables.sql:41](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L41).
  * `time_tag` (`TIMESTAMPTZ(3)`) - GMT timestamp when data was received by the server [sql/create_tables.sql:42](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L42).
  * `value` (`float`, NOT NULL) - Processed value as a double [sql/create_tables.sql:43](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L43).
  * `value_json` (`jsonb`) - Structured value as JSON (e.g., status objects `{s:"OFF"}`) [sql/create_tables.sql:44](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L44).
  * `time_tag_at_source` (`TIMESTAMPTZ(3)`) - Field GMT timestamp from the source device [sql/create_tables.sql:45](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L45).
  * `flags` (`bit(8)`, NOT NULL) - Bit mask (`0x80` invalid, `0x40` source time invalid, `0x20` analog, `0x10` integrity update) [sql/create_tables.sql:46](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L46) [sql/create_tables.sql:57](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L57).
* **`realtime_data` Table:** Mirrors MongoDB real-time snapshots in relational format for reporting tools [sql/create_tables.sql:67-78](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L67-L78).
  * `tag` (`text`, PRIMARY KEY) [sql/create_tables.sql:68-71](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L68-L71).
  * `time_tag` (`TIMESTAMPTZ(3)`) [sql/create_tables.sql:69](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L69).
  * `json_data` (`jsonb`) - Complete document image from MongoDB `realtimeData` [sql/create_tables.sql:70](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L70) [sql/create_tables.sql:77](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L77).

### 3.2 Views and Permissions

Views such as `grafana_hist` and `grafana_realtime` abstract raw tables for Grafana and analytical clients [sql/create_tables.sql:82-112](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L82-L112). Dedicated database users (`grafana`, `json_scada`) are granted scoped select/all privileges [sql/create_tables.sql:105-116](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L105-L116).

Title: "TimescaleDBHistorianMapping"
```mermaid
flowchart TD
    DataProcessor["DataProcessor<br/>src/cs_data_processor/cs_data_processor.js"] -->|"writes SQL files"| SqlFolder["sql/ Folder"]
    SqlLoader["SqlLoaderService<br/>src/process_pg_sql"] -->|"executes SQL into"| HistTable["hist Hypertable<br/>sql/create_tables.sql"]
    HistTable -->|"queried via view"| GrafanaView["grafana_hist View"]
```

Sources: [sql/create_tables.sql:1-116](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L1-L116) [sql/README.md:1-11](https://github.com/riclolsen/json-scada/blob/master/sql/README.md#L1-L11)

---

## 4. Operational and Audit Collections

* **`commandsQueue`:** Queues supervisory and control commands issued by users or automation engines [docs/schema.md:8](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L8) [sql/create_tables.sql:67-78](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L67-L78). It is watched via change streams by protocol drivers for execution [docs/schema.md:29](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L29).
* **`soeData` & `alarmsData`:** Manage sequence-of-events logging and alarm states, with automatic retention cleanups governed by system settings [docs/schema.md:9-10](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L9-L10) [docs/schema.md:30-31](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L30-L31) [mongo_seed/b_create-db.js:120-149](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L120-L149).
* **`userActions`:** Audit log recording operator and system interactions with timestamp indexes (`actionsTimeTagIndex`) [docs/schema.md:16](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L16) [docs/schema.md:36](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L36).

Sources: [docs/schema.md:8-16](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L8-L16) [docs/schema.md:29-36](https://github.com/riclolsen/json-scada/blob/master/docs/schema.md#L29-L36) [sql/create_tables.sql:67-78](https://github.com/riclolsen/json-scada/blob/master/sql/create_tables.sql#L67-L78)

---
