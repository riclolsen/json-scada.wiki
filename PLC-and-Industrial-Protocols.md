# PLC and Industrial Protocols

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/OPC-DA-Server/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Server/AGENTS.md)
- [src/iec61850/iec61850_client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md)
- [src/iec61850/iec61850_client/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go)
- [src/iec61850/iec61850_client/discovery.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/discovery.go)
- [src/iec61850/iec61850_client/loopback_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/loopback_test.go)
- [src/iec61850/iec61850_client/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/main.go)
- [src/iec61850/iec61850_client/mongo_update.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/mongo_update.go)
- [src/iec61850/iec61850_client/rcb_claim.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/rcb_claim.go)
- [src/iec61850/iec61850_client/rcb_claim_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/rcb_claim_test.go)
- [src/iec61850/iec61850_client/report_handler.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/report_handler.go)
- [src/iec61850/iec61850_client/reports.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports.go)
- [src/iec61850/iec61850_client/reports_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports_test.go)
- [src/iec61850/iec61850_client/tags_creation.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/tags_creation.go)
- [src/iec61850/iec61850_client/tags_creation_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/tags_creation_test.go)
- [src/iec61850/iec61850_client/testdata/tagdoc.golden](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/testdata/tagdoc.golden)
- [src/mcp-json-scada-db/src/driver-configuration-skills.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/driver-configuration-skills.ts)
- [src/modbus-go/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/AGENTS.md)
- [src/modbus-go/README.md](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/README.md)
- [src/modbus-go/cmd/modbusclient/README.md](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/cmd/modbusclient/README.md)
- [src/modbus-go/cmd/modbusserver/README.md](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/cmd/modbusserver/README.md)
- [src/modbus-go/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/go.mod)
- [src/modbus-go/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/go.sum)
- [src/modbus-go/internal/clientapp/autotag.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/autotag.go)
- [src/modbus-go/internal/clientapp/clientapp_test.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/clientapp_test.go)
- [src/modbus-go/internal/clientapp/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/connection.go)
- [src/modbus-go/internal/serverapp/watcher.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/serverapp/watcher.go)
- [src/modbus-go/internal/sunspecapp/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/sunspecapp/connection.go)
- [src/plc4j-client/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/AGENTS.md)
- [src/plc4j-client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/README.md)
- [src/plc4j-client/pom.xml](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/pom.xml)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/AutoTagCreator.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/AutoTagCreator.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/CommandsWatcher.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/CommandsWatcher.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/ConfigLoader.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/ConfigLoader.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/EndianUtils.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/EndianUtils.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/ExtractedValue.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/ExtractedValue.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Log.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Log.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/MongoConnector.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/MongoConnector.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/MongoWriter.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/MongoWriter.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Plc4jClient.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Plc4jClient.java)
- [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/TopicParser.java](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/TopicParser.java)

</details>



This page covers the specialized protocol drivers within JSON-SCADA that interface with Programmable Logic Controllers (PLCs), Remote Terminal Units (RTUs), and substation automation equipment. These drivers leverage mature industry libraries such as Apache PLC4X, libiec61850, libplctag, and go-iecp5 to provide high-performance connectivity across diverse industrial hardware ecosystems [src/plc4j-client/pom.xml:30-31](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/pom.xml#L30-L31), [src/iec61850/iec61850_client/README.md:1-5](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L1-L5).

---

## PLC4X Client (Java)

The PLC4X driver is a generic PLC protocol interface implemented in Java using the **Apache PLC4X (PLC4J)** reference libraries [src/plc4j-client/pom.xml:30-31](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/pom.xml#L30-L31). It communicates with various PLCs using a unified API, supporting Modbus (TCP/RTU/ASCII), Siemens S7, ADS, OPC UA, KNXnet/IP, and EtherNet/IP (Logix) [src/plc4j-client/README.md:10](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/README.md#L10).

### Implementation and Data Flow
The core service is orchestrated by `org.jsonscada.plc4jclient.Plc4jClient`, which initializes configuration loading, an independent redundancy thread, a MongoDB bulk writer (`MongoWriter`), and periodic connection scan tasks [src/plc4j-client/AGENTS.md:15-20](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/AGENTS.md#L15-L20), [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Plc4jClient.java:77-144](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Plc4jClient.java#L77-L144).
- **Commands Processing**: The `CommandsWatcher` class monitors the `commandsQueue` collection via a MongoDB change stream, dispatching asynchronous `PlcWriteRequest` operations to connected PLCs [src/plc4j-client/AGENTS.md:17](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/AGENTS.md#L17).
- **Auto-Tagging**: When `autoCreateTags` is enabled, `AutoTagCreator` automatically populates the `realtimeData` collection using unique ID ranges allocated per connection number [src/plc4j-client/AGENTS.md:20](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/AGENTS.md#L20).
- **Endianness Conversion**: `EndianUtils` handles byte-swapping (`LITTLE_ENDIAN`, `BIG_ENDIAN`, `REV_ENDIAN`) during data extraction [src/plc4j-client/AGENTS.md:46](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/AGENTS.md#L46).

Sources: [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Plc4jClient.java:77-144](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Plc4jClient.java#L77-L144), [src/plc4j-client/AGENTS.md:15-28](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/AGENTS.md#L15-L28)

### PLC4X Code Entity Mapping

Title: "PLC4X Code Entity Mapping"
```mermaid
graph TD
    subgraph Natural_Language_Space
        A["PLC4X Driver Instance"] --> B["Command Execution Queue"]
        B --> C["Realtime Tag Database"]
    end

    subgraph Code_Entity_Space
        D["Plc4jClient.main"] --> E["CommandsWatcher"]
        E --> F["PlcConnection.WriteRequestBuilder"]
        F --> G["AutoTagCreator"]
        G --> H["MongoWriter"]
    end

    A -.-> D
    B -.-> E
    C -.-> H
```
Sources: [src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Plc4jClient.java:48-144](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/src/main/java/org/jsonscada/plc4jclient/Plc4jClient.java#L48-L144), [src/plc4j-client/AGENTS.md:15-28](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/AGENTS.md#L15-L28)

---

## IEC 61850 Client

The IEC 61850 driver provides integration with modern substation automation Intelligent Electronic Devices (IEDs) using the **MMS (Manufacturing Message Specification)** protocol over TCP/IP or TLS. It is implemented in Go on top of the `go-iec61850` library [src/iec61850/iec61850_client/README.md:1-5](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L1-L5).

### Implementation Details
- **Connection Loop & Association**: `connectionLoop` and `runConnection` manage TCP/TLS sessions, automatically handling reconnections and periodic integrity polling (`giInterval`) [src/iec61850/iec61850_client/connection.go:42-149](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go#L42-L149).
- **Server Model Discovery**: `discoverServer` walks the ACSI logical device and logical node directories to discover Data Objects, Data Sets, and Report Control Blocks (Buffered `BRCB` and Unbuffered `URCB`) [src/iec61850/iec61850_client/README.md:85-86](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L85-L86).
- **Report-Based Acquisition**: The report handlers process incoming spontaneous reports, converting them into tag values and queueing them for MongoDB updates [src/iec61850/iec61850_client/README.md:13](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L13).

Sources: [src/iec61850/iec61850_client/README.md:1-15](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L1-L15), [src/iec61850/iec61850_client/connection.go:42-149](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go#L42-L149)

### IEC 61850 Code Entity Mapping

Title: "IEC 61850 Code Entity Mapping"
```mermaid
graph TD
    subgraph Natural_Language_Space
        A["IED Substation Device"] --> B["Buffered and Unbuffered Reports"]
        B --> C["MongoDB realtimeData Collection"]
    end

    subgraph Code_Entity_Space
        D["connection.go:connectionLoop"] --> E["discovery.go:discoverServer"]
        E --> F["report_handler.go:reportHandler"]
        F --> G["mongo_update.go:mongoUpdateLoop"]
    end

    A -.-> D
    B -.-> F
    G -.-> C
```
Sources: [src/iec61850/iec61850_client/connection.go:42-65](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go#L42-L65), [src/iec61850/iec61850_client/README.md:1-15](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L1-L15)

---

## PLCTags Client (Allen-Bradley & Omron)

The PLCTags driver uses **libplctag.NET** wrappers to communicate via EtherNet/IP CIP (Common Industrial Protocol) and Modbus TCP.

### Supported Hardware and Architecture
- **Supported Controllers**: Allen-Bradley ControlLogix, CompactLogix, MicroLogix, PLC5, SLC500, and Omron NX/NJ series.
- **Scan Handling**: The `PlcScanHandler` class manages cyclic data acquisition tasks, mapping PLC tags to JSON-SCADA `realtimeData` documents using `protocolSourceObjectAddress` fields.

Sources: [src/plc4j-client/README.md:10-12](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/README.md#L10-L12)

---

## IEC 60870-5-101 Serial Driver

The IEC 60870-5-101 driver is the serial and unbalanced-line counterpart to the IEC 104 protocol driver, implemented in Go using `go-iecp5` [src/iec60870-5/README.md:1-18](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L1-L18).

### Configuration and Transport
- **Serial Settings**: Supports configuration parameters such as `portName` (e.g., `/dev/ttyS0` or `COM3`), `baudRate`, `parity`, and `stopBits` [src/iec60870-5/cmd/iec101server/README.md:77-81](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec101server/README.md#L77-L81).
- **TCP Serial Tunneling**: When `portName` is specified as a `host:port` string with a numeric port, the driver routes FT1.2 frames over a TCP terminal server connection [src/iec60870-5/README.md:121-125](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L121-L125).
- **Addressing & Commands**: Uses Common Address (CA) and Information Object Addresses (IOA) matching the standard JSON-SCADA data model schemas [src/iec60870-5/README.md:96-104](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L96-L104).

Sources: [src/iec60870-5/README.md:1-127](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L1-L127), [src/iec60870-5/cmd/iec101server/README.md:1-92](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec101server/README.md#L1-L92)

---

## Summary of Industrial Protocol Drivers

| Driver Name | Protocol Standard | Implementation Language | Primary Transport | Key Features |
| :--- | :--- | :--- | :--- | :--- |
| **PLC4X** | Modbus, S7, AB, OPC UA | Java (`plc4j-client`) | TCP / Serial / UDP | Auto-tagging, Endian swapping, Multi-endpoint failover |
| **IEC61850** | IEC 61850 MMS / ACSI | Go (`iec61850_client`) | TCP / TLS (Port 3782/102) | Model discovery, BRCB/URCB reports, TLS security |
| **PLCTags** | CIP / EtherNet/IP | .NET (`libplctag`) | Ethernet CIP | Allen-Bradley & Omron cyclic scanning |
| **IEC60870-5-101** | IEC 60870-5-101 | Go (`iec101client`) | Serial / TCP (FT1.2) | Unbalanced link mode, general interrogation, time-sync |

Sources: [src/iec60870-5/README.md:11-18](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L11-L18), [src/iec61850/iec61850_client/README.md:3-8](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L3-L8), [src/plc4j-client/pom.xml:25-31](https://github.com/riclolsen/json-scada/blob/master/src/plc4j-client/pom.xml#L25-L31)

---
