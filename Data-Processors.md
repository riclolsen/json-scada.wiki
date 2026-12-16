# Data Processors

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mongo_seed/b_create-db.js](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js)
- [platform-windows/defender_exclusions.ps1](https://github.com/riclolsen/json-scada/blob/master/platform-windows/defender_exclusions.ps1)
- [platform-windows/defender_perf_report.ps1](https://github.com/riclolsen/json-scada/blob/master/platform-windows/defender_perf_report.ps1)
- [src/cs_custom_processor/src/cs_custom_processor.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/cs_custom_processor.ts)
- [src/cs_custom_processor/src/customized_module.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/customized_module.ts)
- [src/cs_custom_processor/src/jsonscada/config.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/config.ts)
- [src/cs_custom_processor/src/jsonscada/connection-manager.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/connection-manager.ts)
- [src/cs_custom_processor/src/jsonscada/index.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/index.ts)
- [src/cs_custom_processor/src/jsonscada/logger.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/logger.ts)
- [src/cs_custom_processor/src/jsonscada/redundancy.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts)
- [src/cs_custom_processor/src/jsonscada/types.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/types.ts)
- [src/cs_data_processor-go/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor-go/AGENTS.md)
- [src/cs_data_processor-go/README.md](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor-go/README.md)
- [src/cs_data_processor-go/appdefs.go](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor-go/appdefs.go)
- [src/cs_data_processor-go/commstatus.go](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor-go/commstatus.go)
- [src/cs_data_processor-go/main.go](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor-go/main.go)
- [src/cs_data_processor/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/AGENTS.md)
- [src/cs_data_processor/README.md](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md)
- [src/cs_data_processor/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/app-defs.js)
- [src/cs_data_processor/commstatus.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/commstatus.js)
- [src/cs_data_processor/cs_data_processor.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js)
- [src/cs_data_processor/metrics.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/metrics.js)
- [src/cs_data_processor/package.json](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/package.json)
- [src/cs_data_processor/redundancy.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/redundancy.js)
- [src/cs_data_processor/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/simple-logger.js)
- [src/mcp-json-scada-db/.skills/b_create-db.js](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/.skills/b_create-db.js)
- [src/mcp-json-scada-db/src/jsonscada/system-tags.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/system-tags.ts)
- [src/mcp-json-scada-db/src/tools/calculations.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/calculations.ts)
- [src/mcp-json-scada-db/src/tools/tags.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/tags.ts)

</details>



This page documents the data processing tier of JSON-SCADA, which acts as the central intelligence engine transforming raw protocol updates into high-level SCADA information, handling engineering conversions, limit checking, alarms, mathematical calculations, and custom workflow extensions.

Sources: [src/cs_data_processor/README.md:1-15](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L1-L15), [mongo_seed/b_create-db.js:120-148](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L120-L148)

---

## Standard Data Processor (`cs_data_processor`)

The `cs_data_processor` is a service responsible for monitoring raw data updates from protocol drivers via MongoDB Change Streams [src/cs_data_processor/README.md:1-5](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L1-L5). It converts raw values into scaled engineering analogs or status points and propagates updates to realtime collections, Sequence of Events (`soeData`), and historical storage sinks [src/cs_data_processor/README.md:1-14](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L1-L14).

### Processing Pipeline and Data Flow

The processor operates via an event-driven MongoDB change stream pipeline monitoring updates on the `sourceDataUpdate` field across the `realtimeData` collection:

1.  **Change Stream Subscription**: Watches updates on the `sourceDataUpdate` field object [src/cs_data_processor/README.md:1-5](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L1-L5).
2.  **Value Conversion & Deadband**: Computes linear adjustments ($a \cdot x + b$) or digital inversion, and applies deadbands to prevent chatter [src/cs_data_processor/README.md:5-10](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L5-L10).
3.  **Alarm Evaluation**: Evaluates digital transitions and analog limit violations against configured thresholds (`lololoLimit` to `hihihiLimit`), managing the `alarmsData` collection [src/cs_data_processor/AGENTS.md:26-28](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/AGENTS.md#L26-L28).
4.  **Sequence of Events**: Generates entries in `soeData` for digital point transitions with source time tags [src/cs_data_processor/README.md:5-10](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L5-L10).
5.  **Historian & Retention**: Forwards data to PostgreSQL/TimescaleDB and executes daily retention routines (`retention.js`) [src/cs_data_processor/README.md:10-14](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L10-L14), [src/cs_data_processor/AGENTS.md:29](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/AGENTS.md#L29).

Sources: [src/cs_data_processor/README.md:1-14](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L1-L14), [src/cs_data_processor/AGENTS.md:26-31](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/AGENTS.md#L26-L31)

### Load Distribution (Divide Processing)
For large-scale installations, change stream processing can be partitioned across multiple instances using the `JS_CSDATAPROC_DIVIDE_EXP` environment variable, which injects custom match expressions into the pipeline [src/cs_data_processor/README.md:52-60](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L52-L60).

Sources: [src/cs_data_processor/README.md:52-60](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L52-L60)

### System Architecture Diagram: `cs_data_processor`

```mermaid
graph TD
    subgraph "MongoDB_Space"
        RTD["realtimeData"]
        SOE["soeData"]
    end

    subgraph "Code_Entity_Space"
        CSW["cs_data_processor.js"]
        LIMS["limits.js"]
        ALARMS["alarmlist.js"]
        RET["retention.js"]
    end

    subgraph "Historian_Space"
        PG["PostgreSQLTimescaleDB"]
    end

    RTD -- "ChangeStreamSourceDataUpdate" --> CSW
    CSW --> LIMS
    LIMS --> ALARMS
    ALARMS -- "AlarmEvents" --> SOE
    CSW -- "BulkWriteData" --> RTD
    CSW -- "HistoricalWrite" --> PG
    RET -- "DailyCleanup" --> SOE
```
Sources: [src/cs_data_processor/README.md:1-15](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L1-L15), [src/cs_data_processor/AGENTS.md:24-31](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/AGENTS.md#L24-L31)

---

## Calculations Engine (`calculations`)

The calculations engine is a service responsible for computing real-time mathematical expressions and logical formulas defined across point tags. It queries and updates the `realtimeData` collection on a periodic basis.

- **Process Identity**: Identified by the `processName` `CALCULATIONS` in the `processInstances` collection [mongo_seed/b_create-db.js:135-139](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L135-L139).
- **Module Definition**: Evaluates configured formulas and updates tag values.
- **Redundancy**: Implements active/standby state control through `processInstances` keep-alive management [mongo_seed/b_create-db.js:184-188](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L184-L188).

Sources: [mongo_seed/b_create-db.js:135-139](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L135-L139), [mongo_seed/b_create-db.js:184-188](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L184-L188)

---

## Custom Processor (`cs_custom_processor`)

The `cs_custom_processor` is a TypeScript service providing an extensible execution hook for user-defined business logic, cross-tag calculations, or external protocol integrations [src/cs_custom_processor/src/cs_custom_processor.ts:1-29](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/cs_custom_processor.ts#L1-L29).

### Implementation Structure
*   **`ConnectionManager`**: Encapsulates MongoDB connection management (`ConnectionManager`), connection health checking via `checkConnectedMongo`, and collection accessor shortcuts [src/cs_custom_processor/src/jsonscada/connection-manager.ts:36-152](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/connection-manager.ts#L36-L152).
*   **`CustomProcessor`**: The user-customizable entry point defined in `customized_module.ts` and invoked upon successful connection [src/cs_custom_processor/src/customized_module.ts:31-33](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/customized_module.ts#L31-L33).
*   **Redundancy Management**: Managed through `redundancy.ts`, enforcing active/standby failover using the `processInstances` collection check/update loops [src/cs_custom_processor/src/jsonscada/redundancy.ts:41-174](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L41-L174).

### Processing Modes
1.  **Cyclic Processing**: Uses `setInterval` to periodically execute logic (e.g., polling update counters from `realtimeData`) [src/cs_custom_processor/src/customized_module.ts:39-64](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/customized_module.ts#L39-L64).
2.  **By-Exception Change Streams**: Watches auxiliary collections like `userActions` via change streams (`mgr.getUserActionsCollection().watch(...)`), triggering automated commands such as general interrogation requests into `commandsQueue` [src/cs_custom_processor/src/customized_module.ts:74-128](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/customized_module.ts#L74-L128).

Sources: [src/cs_custom_processor/src/cs_custom_processor.ts:1-29](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/cs_custom_processor.ts#L1-L29), [src/cs_custom_processor/src/customized_module.ts:31-137](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/customized_module.ts#L31-L137), [src/cs_custom_processor/src/jsonscada/connection-manager.ts:36-152](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/connection-manager.ts#L36-L152), [src/cs_custom_processor/src/jsonscada/redundancy.ts:41-174](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L41-L174)

### Code-to-System Mapping: Custom Processor

```mermaid
graph LR
    subgraph "Logic_Implementation_Space"
        CM["ConnectionManager"]
        CP["CustomProcessor"]
        MOD["customized_module.ts"]
    end

    subgraph "Execution_Flow_Space"
        CYC["CyclicProcessInterval"]
        STREAM["changeStreamWatch"]
    end

    subgraph "SCADA_Actions_Space"
        CMDQ["commandsQueue"]
        RTDQ["realtimeData"]
        UAC["userActions"]
    end

    CM -- "Initializes" --> CP
    MOD -- "Exports" --> CP
    CP -- "Spawns" --> CYC
    CP -- "Spawns" --> STREAM
    CYC -- "ReadsWrites" --> RTDQ
    STREAM -- "Watches" --> UAC
    STREAM -- "TriggersCommand" --> CMDQ
```
Sources: [src/cs_custom_processor/src/cs_custom_processor.ts:1-29](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/cs_custom_processor.ts#L1-L29), [src/cs_custom_processor/src/customized_module.ts:31-137](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/customized_module.ts#L31-L137), [src/cs_custom_processor/src/jsonscada/connection-manager.ts:36-152](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/connection-manager.ts#L36-L152)

---

## Redundancy and High Availability in Processors

Processors supporting redundancy utilize core redundancy modules to enforce Active/Standby failover behavior across distributed cluster nodes [src/cs_custom_processor/src/jsonscada/redundancy.ts:41-174](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L41-L174).

- **Keep-Alive Heartbeat**: Periodically updates active node identifiers and timestamps within database process records (`processInstances`) [src/cs_custom_processor/src/jsonscada/redundancy.ts:151-167](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L151-L167).
- **Failover Trigger**: Standby nodes monitor keep-alive expiration and promote themselves to active status upon timeout [src/cs_custom_processor/src/jsonscada/redundancy.ts:129-148](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L129-L148).

Sources: [src/cs_custom_processor/src/jsonscada/redundancy.ts:41-174](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L41-L174), [mongo_seed/b_create-db.js:184-188](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L184-L188)

---

## Summary of Processor Configuration

| Feature | Standard Processor (`cs_data_processor`) | Calculations Engine (`calculations`) | Custom Processor (`cs_custom_processor`) |
| :--- | :--- | :--- | :--- |
| **Language & Runtime** | JavaScript (Node.js) | Go | TypeScript (Node.js) |
| **Primary Responsibility** | Change streams, scaling, limit alarms, SOE | Mathematical & logical formulas | User-defined scripts & integrations |
| **Configuration Source** | `json-scada.json` / `JS_CSDATAPROC_DIVIDE_EXP` | `json-scada.json` | Custom module configuration |
| **Write Strategy** | Buffered bulk write | Periodic batch evaluations | Immediate or cyclic polling |
| **Redundancy Model** | Partitioned (Divide Expression) | Active/Standby via `processInstances` | Active/Standby via Redundancy module |

Sources: [src/cs_data_processor/README.md:1-144](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/README.md#L1-L144), [mongo_seed/b_create-db.js:120-218](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L120-L218), [src/cs_custom_processor/src/jsonscada/connection-manager.ts:36-152](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/connection-manager.ts#L36-L152)

---
