# Data Flow Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/JSON-SCADA-Architecture.svg](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg)
- [mongo_seed/b_create-db.js](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js)
- [platform-windows/defender_exclusions.ps1](https://github.com/riclolsen/json-scada/blob/master/platform-windows/defender_exclusions.ps1)
- [platform-windows/defender_perf_report.ps1](https://github.com/riclolsen/json-scada/blob/master/platform-windows/defender_perf_report.ps1)
- [src/cs_data_processor/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/app-defs.js)
- [src/cs_data_processor/cs_data_processor.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js)
- [src/cs_data_processor/metrics.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/metrics.js)
- [src/cs_data_processor/redundancy.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/redundancy.js)
- [src/cs_data_processor/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/simple-logger.js)
- [src/mcp-json-scada-db/.skills/b_create-db.js](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/.skills/b_create-db.js)

</details>



## Purpose and Scope
This page documents the end-to-end data flow architecture of the JSON-SCADA platform. It details how telemetry, status changes, and time-stamped events propagate from physical field devices through protocol drivers, core processing services (such as `src/cs_data_processor/cs_data_processor.js` [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193)), persistence layers (MongoDB and PostgreSQL/TimescaleDB), and out to visualization and control interfaces.

Sources: [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193)

---

## 1. Real-Time Data Acquisition Flow

The primary data acquisition cycle begins at the protocol drivers (e.g., Telegraf, IEC 104, OPC-UA, Modbus). These drivers maintain network connections with field devices or brokers and ingest raw telemetry, status changes, and time-stamped events.

### Source Data Update Pattern
Instead of overwriting entire documents in the `realtimeData` collection, protocol drivers perform atomic updates focused exclusively on the `sourceDataUpdate` nested object. This pattern isolates communication protocols from core processing logic and standardizes telemetry ingestion across all protocol adapters.

*   **Protocol Drivers**: Map protocol-specific addresses to MongoDB documents [mongo_seed/b_create-db.js:1-237](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L1-L237).
*   **Source Document**: The `sourceDataUpdate` structure contains raw attributes including `valueAtSource`, `timeTagAtSource`, and quality flags [src/cs_data_processor/cs_data_processor.js:95-170](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L95-L170).

### Diagram: Acquisition to Processing Architecture
This diagram bridges system concepts of data acquisition to concrete code entities, function targets, and database collections, mapping natural language concepts to their precise implementation files.

```mermaid
graph LR
    subgraph "Field_Layer"
        PLC["PhysicalFieldDevice"]
    end

    subgraph "Protocol_Drivers_Code_Space"
        D3["src/telegraf-listener/index.js"]
    end

    subgraph "Data_Bus_MongoDB"
        RTD[("realtimeData")]
    end

    PLC --> D3
    D3 -->|"update_sourceDataUpdate"| RTD
```
Title: Acquisition to Processing Architecture
Sources: [mongo_seed/b_create-db.js:1-237](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L1-L237), [src/cs_data_processor/cs_data_processor.js:95-170](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L95-L170)

---

## 2. Change Stream Processing (`cs_data_processor`)

The `cs_data_processor` service acts as the central event processing engine [src/cs_data_processor/app-defs.js:21-28](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/app-defs.js#L21-L28). It uses a MongoDB Change Stream aggregation pipeline to watch modifications targeting `sourceDataUpdate` [src/cs_data_processor/cs_data_processor.js:95-128](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L95-L128).

### Pipeline Execution and Instrumentation
1.  **Pipeline Filtering**: The aggregation pipeline filters updates where `updateDescription.updatedFields.sourceDataUpdate` exists and matches configuration filters [src/cs_data_processor/cs_data_processor.js:150-190](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L150-L190).
2.  **Transformation and Alarms**: `cs_data_processor` converts raw protocol values into analogs or statuses, evaluates limits, manages alarm lists, and tracks communication status tags [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193).
3.  **Latency Instrumentation**: Captures stage metrics via `src/cs_data_processor/metrics.js` and exposes operational counters and queue depths [src/cs_data_processor/metrics.js:33-102](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/metrics.js#L33-L102).
4.  **Redundancy State**: Manages active/standby status via `src/cs_data_processor/redundancy.js` [src/cs_data_processor/redundancy.js:30-160](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/redundancy.js#L30-L160).
5.  **Configuration Loading**: Config parameters and database URIs are loaded via `LoadConfig` [src/cs_data_processor/cs_data_processor.js:24](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L24).

### Diagram: Change Stream Processing Code Architecture
```mermaid
graph TD
    subgraph "Change_Stream_Code_Space"
        CSP["src/cs_data_processor/cs_data_processor.js"]
        MET["src/cs_data_processor/metrics.js"]
        RED["src/cs_data_processor/redundancy.js"]
    end

    subgraph "MongoDB_Collections"
        RTD[("realtimeData")]
        SOE[("soeData")]
        PI[("processInstances")]
    end

    RTD -->|"ChangeStreamEvent"| CSP
    CSP -->|"observeStageLatency"| MET
    CSP -->|"updateKeepAlive"| RED
    RED -->|"queryFindOne"| PI
    CSP -->|"insertEvent"| SOE
    CSP -->|"bulkWrite"| RTD
```
Title: Change Stream Processing Code Architecture
Sources: [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193), [src/cs_data_processor/metrics.js:33-102](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/metrics.js#L33-L102), [src/cs_data_processor/redundancy.js:30-160](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/redundancy.js#L30-L160)

---

## 3. Historical Data Flow (Historian)

JSON-SCADA implements a dual-persistence strategy. MongoDB handles real-time state and immediate caching, while PostgreSQL paired with TimescaleDB stores long-term historical time-series data [docs/JSON-SCADA-Architecture.svg:1](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg#L1).

### SQL Batching and Queueing
The processor queues historical and real-time updates into internal FIFO structures and batch-writes them to the persistence tiers [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193).

1.  **Deadband Evaluation**: Values changing beyond the historian deadband are queued for archival.
2.  **Persistence Targets**:
    *   `soeData`: MongoDB circular collection for Sequence of Events.
    *   `hist`: PostgreSQL TimescaleDB hypertable for high-frequency analog and digital history [docs/JSON-SCADA-Architecture.svg:1](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg#L1).

Sources: [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193), [docs/JSON-SCADA-Architecture.svg:1](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg#L1)

---

## 4. Control Actions Flow (`commandsQueue`)

Control commands flow in the reverse direction of telemetry, propagating from supervisory user interfaces down to physical field devices through the `commandsQueue` collection.

### Command Execution Steps
1.  **Invocation**: Web HMI or AdminUI initiates a write or control request via authentication and real-time endpoints [docs/JSON-SCADA-Architecture.svg:1](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg#L1).
2.  **Queue Insertion**: A document is written to `commandsQueue`.
3.  **Driver Consumption**: Protocol drivers monitor `commandsQueue` via change streams or database polling, translating commands into protocol frames [mongo_seed/b_create-db.js:1-237](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L1-L237).
4.  **Feedback Loop**: Upon receiving positive device acknowledgment, the driver updates `sourceDataUpdate` in `realtimeData` [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193).

### Sequence Diagram: Command Execution Flow
```mermaid
sequenceDiagram
    participant UI as "Web_HMI"
    participant SVR as "server_realtime_auth"
    participant DB as "commandsQueue"
    participant DRV as "protocol_driver"
    participant DEV as "Field_Device"

    UI->>SVR: "Invoke_Write_Request"
    SVR->>DB: "insertOne(command)"
    DB-->>DRV: "ChangeStreamEvent"
    DRV->>DEV: "Protocol_Command_Frame"
    DEV-->>DRV: "ACK_Response"
    DRV->>DB: "updateCommandStatus"
    DRV->>DB: "update_realtimeData(sourceDataUpdate)"
```
Title: Control Command Execution Sequence
Sources: [mongo_seed/b_create-db.js:1-237](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/b_create-db.js#L1-L237), [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193)

---

## 5. Visualization Layer Data Flow

The visualization layer connects to persistence and service layers based on client display requirements:

1.  **Real-time HMI**: Web HMI front-ends retrieve live tag states via API endpoints and WebSocket streams connected to `realtimeData` [docs/JSON-SCADA-Architecture.svg:1](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg#L1).
2.  **Historical Dashboards**: Grafana queries PostgreSQL/TimescaleDB directly, authenticated via reverse-proxy header injection (`X-WEBAUTH-USER`) [docs/JSON-SCADA-Architecture.svg:1](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg#L1).
3.  **Event and Alarm Views**: Event viewers pull real-time alarms and SOE records from `soeData` and connection statistics [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193).

Sources: [docs/JSON-SCADA-Architecture.svg:1](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg#L1), [src/cs_data_processor/cs_data_processor.js:1-193](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/cs_data_processor.js#L1-L193)

---
