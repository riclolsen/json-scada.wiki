# Telegraf Integration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [conf-templates/telegraf.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/telegraf.conf)
- [docs/JSON-SCADA_Connections.drawio](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Connections.drawio)
- [docs/JSON-SCADA_Connections.png](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Connections.png)
- [src/telegraf-listener/README.md](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md)
- [src/telegraf-listener/index.js](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js)
- [src/telegraf-listener/package.json](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/package.json)

</details>



## Purpose and Scope

The Telegraf Integration in JSON-SCADA provides a mechanism for collecting system metrics, application performance data, and industrial protocol telemetry (such as SNMP, OPC-UA, and MQTT) using the InfluxData Telegraf agent [src/telegraf-listener/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L5). This integration is managed by the `telegraf-listener` driver (`src/telegraf-listener/index.js`), which operates as a UDP JSON receiver, parsing incoming metrics and mapping them directly into the JSON-SCADA `realtimeData` collection [src/telegraf-listener/index.js:1-24](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L1-L24), [src/telegraf-listener/README.md:1-7](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L1-L7).

Sources: [src/telegraf-listener/index.js:1-24](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L1-L24), [src/telegraf-listener/README.md:1-7](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L1-L7)

## Architecture and Data Flow

The integration implements a push-based data model where Telegraf instances collect statistics through input plugins and transmit payloads over UDP to the `telegraf-listener` service [src/telegraf-listener/README.md:3-14](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L14).

### Data Flow Diagram

The following diagram illustrates the execution path from Telegraf input plugins to the JSON-SCADA database, mapping runtime components to their underlying code entities.

**Telegraf to JSON-SCADA Data Path**
```mermaid
graph LR
    subgraph TelegrafAgent["Telegraf Agent"]
        IN["inputs.win_perf_counters"]
        OPC_IN["inputs.opcua"]
        MQTT_IN["inputs.mqtt_consumer"]
        OUT["outputs.socket_writer"]
    end

    subgraph TelegrafListenerService["telegraf-listener index.js"]
        UDP["serverUdpSocket dgram"]
        PROC["processMessageJSON data"]
        VQ["ValuesQueue queue-fifo"]
    end

    subgraph JSONScadaCore["JSON-SCADA Core"]
        MDB["MongoDB realtimeData"]
        CSDP["cs_data_processor"]
    end

    IN --> OUT
    OPC_IN --> OUT
    MQTT_IN --> OUT
    OUT -->|UDP JSON Port 51920| UDP
    UDP --> PROC
    PROC --> VQ
    VQ -->|bulkWrite| MDB
    MDB -->|Change Stream| CSDP
```
Sources: [src/telegraf-listener/index.js:36-40](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L36-L40), [src/telegraf-listener/index.js:102-129](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L102-L129), [src/telegraf-listener/README.md:1-15](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L1-L15)

## The Telegraf Listener Driver

The `telegraf-listener` is implemented as a Node.js protocol driver [src/telegraf-listener/package.json:1-5](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/package.json#L1-L5). It initializes a UDP socket using Node.js's built-in `dgram` module [src/telegraf-listener/index.js:38-40](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L38-L40) to capture incoming JSON messages [src/telegraf-listener/index.js:103-130](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L103-L130).

### Key Functions and Logic
- **UDP Listener**: Binds by default to port `51920` on interface `0.0.0.0` [src/telegraf-listener/index.js:27-28](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L27-L28). Origins can be restricted using the `RestrictIPOrigins` whitelist array [src/telegraf-listener/index.js:29](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L29), populated from the `ipAddresses` configuration property [src/telegraf-listener/README.md:66](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L66).
- **Message Parsing**: The `processMessageJSON` function [src/telegraf-listener/index.js:132-216](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L132-L216) inspects incoming JSON structures, evaluating:
    - `tags`: Mapped to construct hierarchical JSON-SCADA grouping structures (`group1`, `group2`, `group3`) [src/telegraf-listener/index.js:139-179](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L139-L179).
    - `fields`: Converted into individual tag metrics within JSON-SCADA [src/telegraf-listener/index.js:135-136](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L135-L136).
    - `timestamp`: Translated from Unix epoch seconds to a JavaScript `Date` object assigned to `timeTagAtSource` [src/telegraf-listener/index.js:211-212](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L211-L212).
- **Tag Hierarchy**: Uses a tilde separator (`~`, defined as `grpSep` [src/telegraf-listener/index.js:41-42](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L41-L42)) to form composite tag identifiers (e.g., combining host and metric fields into unique keys).

### Redundancy Control
The driver incorporates standard JSON-SCADA active/standby redundancy verification by checking the `ProcessActive` boolean flag [src/telegraf-listener/index.js:25](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L25) prior to processing messages in the UDP message event listener [src/telegraf-listener/index.js:126](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L126).

Sources: [src/telegraf-listener/index.js:25-42](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L25-L42), [src/telegraf-listener/index.js:125-130](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L125-L130), [src/telegraf-listener/index.js:132-216](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L132-L216)

## Telegraf Configuration

Telegraf requires explicit configuration of both input and output plugins to interface correctly with the JSON-SCADA infrastructure [src/telegraf-listener/README.md:9-15](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L9-L15).

### Output Configuration (`socket_writer`)
Telegraf utilizes the `socket_writer` output plugin configured for UDP transport with JSON data formatting [src/telegraf-listener/README.md:9-14](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L9-L14), [conf-templates/telegraf.conf:1-11](https://github.com/riclolsen/json-scada/blob/master/conf-templates/telegraf.conf#L1-L11).

```toml
[[outputs.socket_writer]]
  address = "udp://127.0.0.1:51920"
  data_format = "json"
```
Sources: [src/telegraf-listener/README.md:9-15](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L9-L15), [conf-templates/telegraf.conf:1-11](https://github.com/riclolsen/json-scada/blob/master/conf-templates/telegraf.conf#L1-L11)

### Input Plugin Examples
System metrics are gathered via template configurations such as Windows Performance Counters [conf-templates/telegraf.conf:111-142](https://github.com/riclolsen/json-scada/blob/master/conf-templates/telegraf.conf#L111-L142).

```toml
[[inputs.win_perf_counters]]
  [inputs.win_perf_counters.tags]
    group1 = "TelegrafPerf"
    group2 = "Stats"
    group3 = ""

  [[inputs.win_perf_counters.object]]
    ObjectName = "Processor"
    Instances = ["_Total"]
    Counters = ["% Idle Time"]
    Measurement = "win_cpu"
    IncludeTotal = true
```
Sources: [conf-templates/telegraf.conf:111-142](https://github.com/riclolsen/json-scada/blob/master/conf-templates/telegraf.conf#L111-L142)

## Driver Implementation Details and Mapping

The driver manages its runtime persistence and connection parameters via MongoDB collections, specifically `protocolDriverInstances` [src/telegraf-listener/index.js:82](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L82) and `protocolConnections` [src/telegraf-listener/index.js:83](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L83).

### Mapping Telegraf JSON to Code Entities

The diagram below bridges natural language concepts to internal classes and database schemas within the driver (`src/telegraf-listener/index.js`), connecting `TelegrafJSON` structures to `TelegrafListener` methods and `RealtimeData` records.

**Data Mapping Logic**
```mermaid
classDiagram
    class TelegrafJSON {
        +String name
        +Object tags
        +Object fields
        +Number timestamp
    }
    class TelegrafListener {
        +processMessageJSON(data)
        +Queue ValuesQueue
        +MongoClient MongoClient
    }
    class RealtimeData {
        +String tag
        +Double value
        +String group1
        +String group2
        +Date timeTagAtSource
    }

    TelegrafJSON --> TelegrafListener : "Parsed by JSON.parse"
    TelegrafListener --> RealtimeData : "Maps data.tags.group1 to group1"
    TelegrafListener --> RealtimeData : "Maps data.tags.host to group2"
    TelegrafListener --> RealtimeData : "Constructs tag name using grpSep"
```
Sources: [src/telegraf-listener/index.js:131-169](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L131-L169)

### Configuration Requirements
1. **Instance Definition**: A document must be provisioned in `protocolDriverInstances` specifying `protocolDriver: "TELEGRAF-LISTENER"` [src/telegraf-listener/README.md:23-31](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L23-L31).
2. **Connection Definition**: A document in `protocolConnections` establishes binding parameters and security constraints [src/telegraf-listener/README.md:46-57](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L46-L57).
    - `ipAddressLocalBind`: Local interface and UDP port (e.g., `"0.0.0.0:51920"`) [src/telegraf-listener/README.md:54](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L54).
    - `ipAddresses`: Array of permitted source IP addresses [src/telegraf-listener/README.md:56](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L56).

Sources: [src/telegraf-listener/index.js:131-169](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L131-L169), [src/telegraf-listener/README.md:18-67](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L18-L67)

## Monitoring and Replication

The `telegraf-listener` functions exclusively in a **monitoring direction** and cannot transmit control commands back to external devices or agents [src/telegraf-listener/README.md:7](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L7). Beyond standard Telegraf agents, the listener accepts arbitrary JSON payloads conforming to the expected schema via alternative custom UDP clients [src/telegraf-listener/index.js:23](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L23).

Sources: [src/telegraf-listener/index.js:22-24](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L22-L24), [src/telegraf-listener/README.md:3-7](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L7)

---
