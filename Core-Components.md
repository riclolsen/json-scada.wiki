# Core Components

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/docs/AGENTS.md)
- [docs/DEVELOPER_GUIDE.md](https://github.com/riclolsen/json-scada/blob/master/docs/DEVELOPER_GUIDE.md)
- [docs/build_windows.md](https://github.com/riclolsen/json-scada/blob/master/docs/build_windows.md)
- [docs/n8n-integration.md](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md)
- [docs/nodered-integration.md](https://github.com/riclolsen/json-scada/blob/master/docs/nodered-integration.md)
- [platform-windows/install_nodered.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/install_nodered.bat)
- [sql/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/sql/AGENTS.md)
- [src/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md)
- [src/AdminUI/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/AGENTS.md)
- [src/AdminUI/package.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json)
- [src/AdminUI/src/components/SVGPreviewPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SVGPreviewPage.vue)
- [src/AdminUI/src/lib/sage/previewScripts.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/previewScripts.js)
- [src/AdminUI/src/lib/sage/sageEngine.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js)
- [src/telegraf-listener/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/AGENTS.md)

</details>



The purpose of this page is to provide a high-level overview of the core application components that form the backbone of the JSON-SCADA platform [src/AGENTS.md:1-10](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L1-L10). These components manage the continuous lifecycle of real-time industrial data from ingestion and processing to alarm generation, historical archiving, and user interaction [src/mcp-json-scada-db/README.md:1-15](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L1-L15).

As a parent page, this section summarizes each core sub-system and links to dedicated child pages for deep technical details.

### System Overview Diagram

The following diagram illustrates the relationship between the core services and the shared data hubs (`realtimeData` in MongoDB and historical storage in PostgreSQL/TimescaleDB) [src/AGENTS.md:1-35](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L1-L35).

**Core Service Interactions**
```mermaid
graph TD
    subgraph "Data Acquisition"
        PD["Protocol Drivers"]
    end

    subgraph "Core Processing"
        CSDP["cs_data_processor"]
        CSCP["cs_custom_processor"]
        CALC["Calculations Engine"]
    end

    subgraph "Persistence & API"
        MDB["MongoDB realtimeData"]
        PG["PostgreSQL TimescaleDB"]
        SRA["server_realtime_auth"]
    end

    PD -->|"Update"| MDB
    MDB -->|"Change Stream"| CSDP
    MDB -->|"Change Stream"| CSCP
    CSDP -->|"Bulk Write"| MDB
    CSDP -->|"SQL Batch"| PG
    CALC -->|"Compute"| MDB
    SRA -->|"Read/Write"| MDB
    SRA -->|"Query"| PG
```
Sources: [src/AGENTS.md:1-35](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L1-L35), [src/mcp-json-scada-db/AGENTS.md:1-20](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L1-L20)

---

## Realtime Server and Authentication

The `server_realtime_auth` service serves as the primary gateway for user interaction, web interfaces, and external API integrations [src/AGENTS.md:54](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L54). It provides an OPC-UA inspired JSON API, GraphQL endpoints, and WebSocket support alongside JWT authentication and optional LDAP integration [src/AGENTS.md:54](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L54).

For details, see [Realtime Server and Authentication](/riclolsen/json-scada/wiki/Realtime-Server-and-Authentication).

Sources: [src/AGENTS.md:54](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L54), [src/mcp-json-scada-db/AGENTS.md:25-30](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L25-L30)

---

## Data Processors

Data processing across the platform is handled by reactive and cyclic services designed to transform, evaluate, and compute operational data [src/AGENTS.md:55-60](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L55-L60). The primary change stream engine watches MongoDB collections to execute value scaling, conversion routines, and batch updates [src/AGENTS.md:59-60](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L59-L60).

For details, see [Data Processors](/riclolsen/json-scada/wiki/Data-Processors).

Sources: [src/AGENTS.md:55-60](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L55-L60), [src/mcp-json-scada-db/src/jsonscada/system-tags.ts:18-22](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/system-tags.ts#L18-L22)

---

## Alarm System

The alarm system handles real-time limit checking, Sequence of Events (SOE) recording, acknowledgment tracking, and audible alerts [src/mcp-json-scada-db/README.md:12-15](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L12-L15). It evaluates multi-level thresholds and coordinates priority handling across the platform, utilizing capped collections for event tracing [src/mcp-json-scada-db/src/jsonscada/system-tags.ts:90-110](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/system-tags.ts#L90-L110).

For details, see [Alarm System](/riclolsen/json-scada/wiki/Alarm-System).

Sources: [src/mcp-json-scada-db/README.md:12-15](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L12-L15), [src/mcp-json-scada-db/src/jsonscada/system-tags.ts:90-110](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/system-tags.ts#L90-L110)

---

## Historian and Data Retention

JSON-SCADA implements a dual-database design where MongoDB handles real-time tag states while PostgreSQL combined with TimescaleDB manages long-term historical time-series data [src/AGENTS.md:58-62](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L58-L62). The data processor forwards records using dead-band logic and queued batch writers to optimize performance [src/AGENTS.md:62](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L62).

For details, see [Historian and Data Retention](/riclolsen/json-scada/wiki/Historian-and-Data-Retention).

Sources: [src/AGENTS.md:58-62](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L58-L62), [src/mcp-json-scada-db/AGENTS.md:1-10](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L1-L10)

---

## Component-to-Code Mapping

This diagram maps logical system roles to specific code entities and source files within the codebase, bridging natural language architecture concepts to concrete code identifiers [src/AGENTS.md:46-70](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L46-L70).

**Component to Code Mapping**
```mermaid
graph LR
    subgraph "API & Security Space"
        SRA_F["src/server_realtime_auth/index.js"]
        GQL_S["src/server_realtime_auth/graphql-server.js"]
    end

    subgraph "Processing Space"
        CSDP_F["src/cs_data_processor/cs_data_processor.js"]
        CUSTOM["src/cs_custom_processor/"]
        CALC["src/calculations/main.go"]
    end

    subgraph "Database Space"
        MDB_COLL_RT["MongoDB: realtimeData"]
        MDB_COLL_SOE["MongoDB: soeData"]
        PG_TAB_HIST["PostgreSQL: hist"]
    end

    SRA_F -->|"GraphQL"| GQL_S
    SRA_F -->|"CRUD Tags"| MDB_COLL_RT
    CSDP_F -->|"Watch Change Stream"| MDB_COLL_RT
    CSDP_F -->|"Update"| MDB_COLL_RT
    CSDP_F -->|"Insert SOE"| MDB_COLL_SOE
    CSDP_F -->|"Insert History"| PG_TAB_HIST
    CALC -->|"Read/Write"| MDB_COLL_RT
```
Sources: [src/AGENTS.md:46-70](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md#L46-L70), [src/mcp-json-scada-db/AGENTS.md:25-40](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L25-L40)

---
