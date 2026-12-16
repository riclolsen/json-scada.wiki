# One-Way Replication Setup

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/mongofw/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/AGENTS.md)
- [src/mongofw/README.md](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md)
- [src/mongofw/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/app-defs.js)
- [src/mongofw/customized_module.js](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js)
- [src/mongofw/index.js](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/index.js)
- [src/mongofw/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/load-config.js)
- [src/mongofw/package.json](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/package.json)
- [src/mongofw/redundancy.js](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/redundancy.js)
- [src/mongofw/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/simple-logger.js)
- [src/mongowr/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/AGENTS.md)
- [src/mongowr/README.md](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md)
- [src/mongowr/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/app-defs.js)
- [src/mongowr/customized_module.js](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js)
- [src/mongowr/index.js](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/index.js)
- [src/mongowr/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/load-config.js)
- [src/mongowr/package.json](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/package.json)
- [src/mongowr/redundancy.js](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/redundancy.js)
- [src/mongowr/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/simple-logger.js)

</details>



Configure `mongofw` and `mongowr` services for one-way MongoDB replication between JSON-SCADA instances.

The One-Way Replication mechanism in JSON-SCADA synchronizes real-time data, state changes, and security events between independent instances across a unidirectional network boundary (such as a data diode or air-gapped perimeter). The architecture uses a sender-receiver pair communicating via UDP packets without a return TCP/IP path [src/mongofw/README.md:3-7](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L3-L7), [src/mongowr/README.md:3-6](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L3-L6).

The system consists of two primary services:
1.  **`mongofw` (Forwarder):** Monitors a source MongoDB instance via change streams and broadcasts compressed, authenticated UDP packets [src/mongofw/customized_module.js:3-6](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L3-L6).
2.  **`mongowr` (Writer):** Receives UDP packets, verifies authentication and freshness, journals payloads, and writes updates to the destination MongoDB instance [src/mongowr/customized_module.js:2-5](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js#L2-L5).

Sources: [src/mongofw/README.md:3-7](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L3-L7), [src/mongowr/README.md:3-6](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L3-L6), [src/mongofw/customized_module.js:3-6](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L3-L6), [src/mongowr/customized_module.js:2-5](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js#L2-L5)

## System Architecture and Data Flow

The replication engine captures point updates, deletions, and security events from source collections (`realtimeData`, `secEvents`), compresses them using `zlib`, and signs them with an HMAC-SHA-256 key before transmission [src/mongofw/customized_module.js:14-28](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L14-L28), [src/mongofw/README.md:14-32](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L14-L32).

### Replication Data Flow

Title: Replication Data Flow
```mermaid
graph LR
    subgraph "SourceInstance"
        A["realtimeData"] -- "watch" --> B["CustomProcessor"]
        B -- "signPacket" --> C["zlib"]
        C -- "dgram" --> D["UDP_Broadcast"]
    end

    D -- "DataDiode" --> E["dgram_socket"]

    subgraph "DestinationInstance"
        E -- "verifyPacket" --> F["CustomProcessor"]
        F -- "bulkWrite" --> G["replicationUdpReceipts"]
        F -- "inflateSync" --> H["realtimeData"]
    end
```
Sources: [src/mongofw/customized_module.js:121-148](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L121-L148), [src/mongowr/customized_module.js:59-107](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js#L59-L107), [src/mongowr/customized_module.js:143-160](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js#L143-L160)

## Component Implementation

### `mongofw` (Forwarder)
The forwarder service executes `CustomProcessor` [src/mongofw/customized_module.js:44-60](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L44-L60) to manage continuous synchronization:
*   **Change Stream Capture:** Uses `realtime.watch()` to monitor inserts, updates, and deletes [src/mongofw/customized_module.js:163-172](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L163-L172).
*   **Backfill Management:** Automatically maintains a time-series collection `backfillData` to preserve historical states for `BACKFILL_EXPIRATION` days and replays recent windows via `storeBackfill` [src/mongofw/customized_module.js:103-136](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L103-L136).
*   **Integrity Sync:** Periodically performs point-list reconciliation (`enqueueDbSync`) to ensure destination alignment and transmit deletions for unmapped points [src/mongofw/customized_module.js:158-160](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L158-L160).
*   **Redundancy Lease:** Coordinates active status using `Redundancy.Start()` over the `processInstances` collection [src/mongofw/index.js:55](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/index.js#L55), [src/mongofw/redundancy.js:27-92](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/redundancy.js#L27-L92).

Sources: [src/mongofw/customized_module.js:44-192](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/customized_module.js#L44-L192), [src/mongowr/README.md:10-40](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L10-L40), [src/mongofw/index.js:55](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/index.js#L55), [src/mongofw/redundancy.js:27-92](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/redundancy.js#L27-L92)

### `mongowr` (Writer)
The writer service listens on the designated UDP port and commits incoming payloads:
*   **UDP Ingestion & Authentication:** Binds a `dgram` socket and passes incoming buffers through `verifyPacket` (`udp-auth.js`) to enforce HMAC integrity and freshness windows [src/mongowr/customized_module.js:59-72](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js#L59-L72).
*   **Durable Journaling:** Inserts nonces and raw compressed payloads into `replicationUdpReceipts` with majority write concern before parsing or applying updates [src/mongowr/customized_module.js:143-153](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js#L143-L153).
*   **Database Writes:** Decodes packets with `zlib.inflateSync`, tracking sequence numbers and logging gaps, then applies point updates and security events to `realtimeData` and `secEvents` [src/mongowr/customized_module.js:143-177](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js#L143-L177).

Sources: [src/mongowr/customized_module.js:40-177](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/customized_module.js#L40-L177), [src/mongowr/README.md:10-36](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L10-L36)

## UDP Authentication and Security

To secure the unidirectional UDP link against tampering or replay attacks, both services require a shared 32-byte secret key loaded via `load-config.js` [src/mongofw/load-config.js:72-78](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/load-config.js#L72-L78), [src/mongowr/load-config.js:72-78](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/load-config.js#L72-L78):
*   **Key File:** Generated using an isolated utility (`openssl rand -out replication.key 32`) with restricted file permissions (`umask 077`). Configured via `udpAuthKeyFile` in `json-scada.json` or overridden by `JS_MONGOFW_UDP_KEY_FILE` / `JS_MONGOWR_UDP_KEY_FILE` [src/mongofw/README.md:52-58](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L52-L58).
*   **Packet Verification:** The receiver checks HMAC-SHA-256 tags, discarding packets older than 60 seconds or further than 5 seconds ahead of system time [src/mongowr/README.md:49-51](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L49-L51).

Sources: [src/mongofw/load-config.js:72-78](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/load-config.js#L72-L78), [src/mongowr/load-config.js:72-78](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/load-config.js#L72-L78), [src/mongowr/README.md:45-61](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L45-L61)

## Configuration Parameters

### Forwarder Settings (`mongofw`)
| Parameter | Default | Description |
| :--- | :--- | :--- |
| `IP_DESTINATION` | `255.255.255.255` | Destination IP or broadcast address for UDP packets [src/mongofw/app-defs.js:25](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/app-defs.js#L25) |
| `UDP_PORT` | `12345` | UDP transmission port [src/mongofw/app-defs.js:26](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/app-defs.js#L26) |
| `INTERVAL_INTEGRITY` | `3600` | Full point-list synchronization interval in seconds [src/mongofw/app-defs.js:34](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/app-defs.js#L34) |
| `BACKFILL_EXPIRATION` | `7` | Retention period for `backfillData` in days [src/mongofw/app-defs.js:35](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/app-defs.js#L35) |
| `BACKFILL_REPLAY_INTERVAL` | `3` | Lookback window for replaying archived changes in days [src/mongofw/README.md:83](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L83) |

Sources: [src/mongofw/app-defs.js:20-36](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/app-defs.js#L20-L36), [src/mongofw/README.md:68-85](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L68-L85)

### Writer Settings (`mongowr`)
| Parameter | Default | Description |
| :--- | :--- | :--- |
| `IP_BIND` | `0.0.0.0` | Local network interface binding for UDP listener [src/mongowr/README.md:68](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L68) |
| `UDP_PORT` | `12345` | UDP listening port [src/mongowr/README.md:69](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L69) |
| `MAX_QUEUE` | `5000` | Maximum queued packets before clearing buffer [src/mongowr/README.md:70](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L70) |
| `MAX_MSG_SEQ` | `50` | Maximum messages accumulated per bulk write operation [src/mongowr/README.md:71](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L71) |
| `INTERVAL_AFTER_WRITE` | `100` ms | Pause interval after bulk write operations [src/mongowr/README.md:72](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L72) |

Sources: [src/mongowr/README.md:64-75](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L64-L75)

## Code Entity Mapping

Title: Replication Code Entity Mapping
```mermaid
classDiagram
    class mongofw_index {
        +run()
    }
    class mongofw_customized_module {
        +CustomProcessor()
        +forward()
    }
    class mongowr_index {
        +run()
    }
    class mongowr_customized_module {
        +CustomProcessor()
        +readBatch()
    }
    class LoadConfig {
        +LoadConfig()
        +UdpAuthKey
    }
    class Redundancy {
        +Start()
        +ProcessStateIsActive()
    }

    mongofw_index --> mongofw_customized_module : "invokes"
    mongowr_index --> mongowr_customized_module : "invokes"
    mongofw_index --> LoadConfig : "parses config"
    mongowr_index --> LoadConfig : "parses config"
    mongofw_index --> Redundancy : "manages lease"
    mongowr_index --> Redundancy : "manages lease"
```
Sources: [src/mongofw/index.js:37-56](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/index.js#L37-L56), [src/mongowr/index.js:37-56](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/index.js#L37-L56), [src/mongofw/load-config.js:26-81](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/load-config.js#L26-L81), [src/mongofw/redundancy.js:27-92](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/redundancy.js#L27-L92)

## Service Management and Deployment

Both services are initialized through standard entry points `src/mongofw/index.js` and `src/mongowr/index.js`, accepting three command-line arguments: instance number, log level, and path to the JSON-SCADA configuration file [src/mongofw/index.js:29-37](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/index.js#L29-L37), [src/mongowr/index.js:29-37](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/index.js#L29-L37).

In production Linux environments, they run via Supervisor or systemd units, ensuring automatic restarts and proper startup sequencing behind primary protocol daemons [src/mongowr/README.md:77-96](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L77-L96), [src/mongofw/README.md:90-111](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L90-L111).

Sources: [src/mongofw/index.js:29-37](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/index.js#L29-L37), [src/mongowr/index.js:29-37](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/index.js#L29-L37), [src/mongofw/README.md:90-111](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L90-L111), [src/mongowr/README.md:77-96](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L77-L96)

---
