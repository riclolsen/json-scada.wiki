# MQTT-Sparkplug Driver

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/mqtt-sparkplug/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md)
- [src/mqtt-sparkplug/README.md](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md)
- [src/mqtt-sparkplug/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/app-defs.js)
- [src/mqtt-sparkplug/auto-tag.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/auto-tag.js)
- [src/mqtt-sparkplug/cast.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js)
- [src/mqtt-sparkplug/device-simul.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/device-simul.js)
- [src/mqtt-sparkplug/index.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/index.js)
- [src/mqtt-sparkplug/package.json](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/package.json)
- [src/mqtt-sparkplug/redundancy.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/redundancy.js)
- [src/mqtt-sparkplug/sparkplug-client.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-client.js)
- [src/mqtt-sparkplug/sparkplug-utils.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-utils.js)
- [src/mqtt-sparkplug/sparkplug-utils.test.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-utils.test.js)

</details>



The MQTT-Sparkplug B driver connects JSON-SCADA to MQTT brokers, acting as a bridge between MQTT topics/Sparkplug B devices and the MongoDB realtime database [src/mqtt-sparkplug/AGENTS.md:1-6](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L1-L6). It supports Sparkplug B host operations, metric handling, automatic tag creation, regular MQTT topic ingestion, GridFS binary storage, scripted payload parsing, and active/standby high availability [src/mqtt-sparkplug/README.md:3-12](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L3-L12).

---

## Core Functionality and Architecture

The driver process is implemented in Node.js with `src/mqtt-sparkplug/index.js` serving as the main entry point [src/mqtt-sparkplug/AGENTS.md:13-16](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L13-L16). It initializes configuration parsing, database connectivity via MongoDB change streams, protocol connection handlers, and queues for incoming and outgoing data [src/mqtt-sparkplug/index.js:20-114](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/index.js#L20-L114).

- **Sparkplug B Integration:** Acts as a Sparkplug primary or non-primary SCADA host, managing node states, births (`NBIRTH`, `DBIRTH`), deaths (`NDEATH`), and data metrics (`DDATA`, `NDATA`, `NCMD`, `DCMD`) [src/mqtt-sparkplug/README.md:3-6](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L3-L6), [src/mqtt-sparkplug/AGENTS.md:30-38](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L30-L38).
- **Data Queues:** Maintains `ValuesQueue` for acquisition updates and `SparkplugPublishQueue` for outbound publishing items [src/mqtt-sparkplug/index.js:64-65](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/index.js#L64-L65).
- **Type Casting & Normalization:** Employs `castSparkplugValue` to normalize numeric widths, 64-bit integers, dates, and booleans [src/mqtt-sparkplug/cast.js:17-42](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js#L17-L42), and normalizes dataset column types via the client adapter [src/mqtt-sparkplug/sparkplug-client.js:161-207](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-client.js#L161-L207).

**Diagram: MQTT-Sparkplug Driver Internal Architecture and Data Flow**

```mermaid
graph TD
    Broker["MQTT Broker"] -->|"Sparkplug and MQTT Messages"| ClientAdapter["sparkplug-client.js"]
    ClientAdapter -->|"Decoded Metrics & Topics"| MainIndex["src/mqtt-sparkplug/index.js"]
    MainIndex -->|"Push Acquisition"| ValuesQueue["ValuesQueue"]
    ValuesQueue -->|"Batch BulkWrite"| Mongo[(MongoDB realtimeData)]
    Mongo -->|"Change Stream ($match / $project)"| MainIndex
    MainIndex -->|"Outbound Values"| PublishQueue["SparkplugPublishQueue"]
    PublishQueue -->|"Periodic Publish Loop"| ClientAdapter
    ClientAdapter -->|"Publish Messages"| Broker
    MainIndex -->|"Binary Files"| GridFS["GridFSBucket"]
    MainIndex -->|"Script Evaluation"| VM["Node.js VM Context"]
```

Sources: [src/mqtt-sparkplug/index.js:20-114](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/index.js#L20-L114), [src/mqtt-sparkplug/sparkplug-client.js:23-207](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-client.js#L23-L207), [src/mqtt-sparkplug/AGENTS.md:13-42](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L13-L42)

### Key Code Entities

| Code Entity | File Path | Responsibility |
|---|---|---|
| `index.js` | `src/mqtt-sparkplug/index.js` | Main entry point, change stream pipeline, queue processing loops, and exception isolation [src/mqtt-sparkplug/AGENTS.md:13-16](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L13-L16) |
| `SparkplugClient` | `src/mqtt-sparkplug/sparkplug-client.js` | MQTT session management, payload encoding/decoding, datatype registry, and dataset normalization [src/mqtt-sparkplug/AGENTS.md:17](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L17) |
| `sparkplug-utils.js` | `src/mqtt-sparkplug/sparkplug-utils.js` | Pure utility helpers for topic matching, command address parsing, JSONPath extraction, and sequence math [src/mqtt-sparkplug/AGENTS.md:18](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L18) |
| `castSparkplugValue` | `src/mqtt-sparkplug/cast.js` | Converts Sparkplug datatype variations into JavaScript numbers, Long integers, Dates, or booleans [src/mqtt-sparkplug/cast.js:17-42](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js#L17-L42) |
| `AutoCreateTag` | `src/mqtt-sparkplug/auto-tag.js` | Automatically provisions new `realtimeData` documents upon discovering new MQTT topics or Sparkplug metrics [src/mqtt-sparkplug/auto-tag.js:136-192](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/auto-tag.js#L136-L192) |
| `ProcessRedundancy` | `src/mqtt-sparkplug/redundancy.js` | Manages active/standby state via `protocolDriverInstances` keep-alive timestamps [src/mqtt-sparkplug/redundancy.js:43-171](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/redundancy.js#L43-L171) |

Sources: [src/mqtt-sparkplug/AGENTS.md:13-25](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L13-L25), [src/mqtt-sparkplug/index.js:20-50](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/index.js#L20-L50), [src/mqtt-sparkplug/cast.js:17-42](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js#L17-L42), [src/mqtt-sparkplug/auto-tag.js:136-192](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/auto-tag.js#L136-L192), [src/mqtt-sparkplug/redundancy.js:43-171](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/redundancy.js#L43-L171)

---

## Sparkplug B Lifecycle and Metric Handling

The Sparkplug B client adapter (`src/mqtt-sparkplug/sparkplug-client.js`) manages MQTT sessions, connection keep-alives, and protocol state.

### Datatype Registry and Normalization
Sparkplug B 3.0 specification allows senders to omit datatypes in `DATA` and `CMD` messages when aliases are used. The `DatatypeRegistry` class in `src/mqtt-sparkplug/sparkplug-client.js` records metric schemas from `NBIRTH` and `DBIRTH` messages, storing them by node locator and name/alias [src/mqtt-sparkplug/sparkplug-client.js:74-143](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-client.js#L74-L143). Subsequent `DATA` messages missing datatypes have their types restored from this registry before decoding [src/mqtt-sparkplug/sparkplug-client.js:95-123](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-client.js#L95-L123).

Additionally, `normalizeDataSet` rewrites dataset columns of non-standard types (such as `Int8` through `UInt32` to `Double`, `UInt64`/`DateTime` to `Int64`, and `Text`/`UUID` to `String`) to prevent protobuf decoding exceptions [src/mqtt-sparkplug/sparkplug-client.js:161-207](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-client.js#L161-L207).

### Value Casting
The `castSparkplugValue` helper maps Sparkplug types to concrete runtime structures:
- `int8`, `int16`, `int32` are mapped via `Int32Array` [src/mqtt-sparkplug/cast.js:18-22](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js#L18-L22).
- `int64` and `uint64` are processed using the `long` library (`Long.fromValue`) [src/mqtt-sparkplug/cast.js:24-33](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js#L24-L33).
- `datetime` values are converted into JavaScript `Date` objects [src/mqtt-sparkplug/cast.js:35-36](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js#L35-L36).
- `boolean` values are coerced using `Boolean()` [src/mqtt-sparkplug/cast.js:38-39](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js#L38-L39).

Sources: [src/mqtt-sparkplug/sparkplug-client.js:74-207](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-client.js#L74-L207), [src/mqtt-sparkplug/cast.js:17-42](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/cast.js#L17-L42)

---

## Topic Filtering, Scripted Payloads, and GridFS

The driver supports robust topic parsing configurations defined in `protocolConnections`:

- **Subscribed Topics (`topics`):** Subscribes to standard MQTT wildcards and Sparkplug filters (e.g., `spBv1.0/#`) [src/mqtt-sparkplug/README.md:83](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L83). Payloads can incorporate JSONPath selectors (e.g., `topic/$.path.to.value`) to target specific sub-properties [src/mqtt-sparkplug/sparkplug-utils.js:41-52](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-utils.js#L41-L52).
- **Binary Files (`topicsAsFiles`):** Captures binary payloads from matching topics and persists them directly into MongoDB via `GridFSBucket` [src/mqtt-sparkplug/README.md:8](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L8), [src/mqtt-sparkplug/index.js:29](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/index.js#L29).
- **Scripted Payloads (`topicsScripted`):** Executes user-defined JavaScript snippets within an isolated Node.js `vm` context [src/mqtt-sparkplug/AGENTS.md:41](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L41). Scripts receive `shared.payload` (string) or `shared.payloadBytes` (`Uint8Array`) and extract values into `shared.dataArray` for tag updates [src/mqtt-sparkplug/README.md:85](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L85), [src/mqtt-sparkplug/AGENTS.md:41](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L41). Execution is guarded by a strict 1-second timeout (`SCRIPT_TIMEOUT_MS`) [src/mqtt-sparkplug/index.js:68](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/index.js#L68).

**Diagram: Incoming Payload Processing Flow**

```mermaid
sequenceDiagram
    participant Broker as "MQTT Broker"
    participant Client as "src/mqtt-sparkplug/sparkplug-client.js"
    participant Index as "src/mqtt-sparkplug/index.js"
    participant VM as "Node.js VM"
    participant AutoTag as "src/mqtt-sparkplug/auto-tag.js"
    participant DB as "MongoDB realtimeData"

    Broker->>Client: "MQTT Message (Topic & Payload)"
    Client->>Index: "Message Event Handler"
    alt "Scripted Topic Match"
        Index->>VM: "Execute topicsScripted script (1s timeout)"
        VM-->>Index: "Return shared.dataArray"
    else "Sparkplug / Regular Topic"
        Index->>AutoTag: "Check / Auto-Create Tag"
        AutoTag->>DB: "Insert new tag if missing"
    end
    Index->>DB: "Write sourceDataUpdate via bulkWrite"
```

Sources: [src/mqtt-sparkplug/README.md:8-9,83-85](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L8-L9), [src/mqtt-sparkplug/index.js:68](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/index.js#L68), [src/mqtt-sparkplug/sparkplug-utils.js:41-52](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/sparkplug-utils.js#L41-L52), [src/mqtt-sparkplug/auto-tag.js:136-192](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/auto-tag.js#L136-L192), [src/mqtt-sparkplug/AGENTS.md:41](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L41)

---

## Redundancy and Active/Standby Failover

High availability and redundancy are managed by `src/mqtt-sparkplug/redundancy.js`, which synchronizes driver instance state against the `protocolDriverInstances` collection in MongoDB [src/mqtt-sparkplug/redundancy.js:43-166](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/redundancy.js#L43-L166).

1. **Active Node Heartbeat:** The active node periodically updates `activeNodeKeepAliveTimeTag` and `activeNodeName` [src/mqtt-sparkplug/redundancy.js:150-165](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/redundancy.js#L150-L165).
2. **Standby Failover:** Standby instances monitor the active node's keep-alive timestamp [src/mqtt-sparkplug/redundancy.js:121-136](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/redundancy.js#L121-L136). If the timestamp remains unchanged for more than four check intervals (`countKeepAliveUpdatesLimit`), the standby node assumes control, marks itself active in MongoDB, and starts processing broker connections [src/mqtt-sparkplug/redundancy.js:137-166](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/redundancy.js#L137-L166).

Sources: [src/mqtt-sparkplug/redundancy.js:28-171](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/redundancy.js#L28-L171)

---

## Configuration and Security Reference

Driver instances and broker connections are configured via MongoDB collections:

- **Driver Instance (`protocolDriverInstances`):** Defines global instance controls, allowed `nodeNames`, active node status, and dynamic log levels [src/mqtt-sparkplug/README.md:48-64](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L48-L64).
- **Protocol Connection (`protocolConnections`):** Specifies broker endpoints (`endpointURLs`), authentication credentials (`username`, `password`), TLS parameters, and feature flags (`commandsEnabled`, `autoCreateTags`) [src/mqtt-sparkplug/README.md:73-106](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L73-L106).

### TLS and Secure Transport Options
Connections support full TLS configuration including client certificates (`localCertFilePath`, `privateKeyFilePath`), PFX bundles (`pfxFilePath`), CA chain validation (`chainValidation`, `rootCertFilePath`), cipher suites, and specific TLS version boundaries (`allowTLSv12`, `allowTLSv13`) [src/mqtt-sparkplug/README.md:94-105](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L94-L105), [src/mqtt-sparkplug/AGENTS.md:32](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L32).

Sources: [src/mqtt-sparkplug/README.md:41-106](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/README.md#L41-L106), [src/mqtt-sparkplug/AGENTS.md:32](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L32)

---

## Device Simulator

For testing and validation without physical hardware, the driver package includes `src/mqtt-sparkplug/device-simul.js` [src/mqtt-sparkplug/AGENTS.md:50](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L50). It uses `src/mqtt-sparkplug/sparkplug-client.js` to emulate an edge node and device, periodically publishing node/device birth certificates (`NBIRTH`, `DBIRTH`), streaming emulated analog/digital metrics (`DDATA`), and handling remote commands (`NCMD`, `DCMD`) [src/mqtt-sparkplug/device-simul.js:61-200](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/device-simul.js#L61-L200).

Sources: [src/mqtt-sparkplug/device-simul.js:1-200](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/device-simul.js#L1-L200), [src/mqtt-sparkplug/AGENTS.md:50](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/AGENTS.md#L50)

---
