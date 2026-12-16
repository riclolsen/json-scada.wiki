# Key Features and Capabilities

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/riclolsen/json-scada/blob/master/README.md)
- [index.md](https://github.com/riclolsen/json-scada/blob/master/index.md)
- [platform-windows/json-scada.nsi](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi)
- [platform-windows/release_notes.txt](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt)
- [src/AdminUI/public/release_notes.txt](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/public/release_notes.txt)
- [src/AdminUI/src/App.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue)

</details>



## Purpose and Scope
This document details the main features and core capabilities of the JSON-SCADA platform [README.md:5-7](https://github.com/riclolsen/json-scada/blob/master/README.md#L5-L7). It outlines multi-protocol support [README.md:22-31](https://github.com/riclolsen/json-scada/blob/master/README.md#L22-L31), horizontal scalability [README.md:64](https://github.com/riclolsen/json-scada/blob/master/README.md#L64), multi-platform deployment [README.md:18-21, 57](https://github.com/riclolsen/json-scada/blob/master/README.md#L18-L21), advanced visualization capabilities [README.md:69, 75](https://github.com/riclolsen/json-scada/blob/master/README.md#L69), comprehensive security features [README.md:70, 71](https://github.com/riclolsen/json-scada/blob/master/README.md#L70), and modular architectural integrations [README.md:65](https://github.com/riclolsen/json-scada/blob/master/README.md#L65).

Sources: [README.md:5-7](https://github.com/riclolsen/json-scada/blob/master/README.md#L5-L7), [README.md:18-31](https://github.com/riclolsen/json-scada/blob/master/README.md#L18-L31), [README.md:57-75](https://github.com/riclolsen/json-scada/blob/master/README.md#L57-L75)

## Multi-Protocol Support
JSON-SCADA includes an extensive suite of protocol drivers developed across Node.js, C#/.NET, Go, and C++ to support bi-directional real-time communication with field devices, RTUs, PLCs, and other control center systems [README.md:22-31, 54](https://github.com/riclolsen/json-scada/blob/master/README.md#L22-L31). Protocol drivers interface with MongoDB collections such as `protocolDriverInstances`, `protocolConnections`, `realtimeData`, and `commandsQueue` [.agents/skills/protocol-driver-development/SKILL.md:14-23](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L14-L23).

### Industrial and Power Systems Protocols
*   **IEC 60870-5-104/101**: Supports both Client and Server modes (`iec104client`, `iec104server`, `iec101client`, `iec101server`) for power grid automation [README.md:24-25](https://github.com/riclolsen/json-scada/blob/master/README.md#L24-L25). Drivers handle auto-creation of tags and cyclic data polling [platform-windows/release_notes.txt:143](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L143).
*   **DNP3**: Implementation of Client and Server modes (`dnp3client`, `dnp3server`) using underlying stack integrations [README.md:26](https://github.com/riclolsen/json-scada/blob/master/README.md#L26). Includes high-performance Go-based and C++ drivers with automatic point mapping [platform-windows/release_notes.txt:142-143](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L142-L143).
*   **IEC 61850**: MMS-based client and server components (`iec61850client`, `iec61850server`) for substation automation and intelligent electronic device (IED) integration [README.md:22](https://github.com/riclolsen/json-scada/blob/master/README.md#L22).
*   **OPC-UA**: Full Client (`opcuaclient`) and Server (`opcuaserver`) implementation. The client supports auto-discovery of nodes and tags via address space browsing [.agents/skills/protocol-driver-development/SKILL.md:42-51](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L42-L51).
*   **Modbus & PLC4X**: Integration via Modbus client/server (`modbusclient`, `modbusserver`) and PLC4X/Java client (`plc4jclient`) supporting Modbus TCP/RTU/ASCII as well as S7 and Allen-Bradley PLCs [README.md:31](https://github.com/riclolsen/json-scada/blob/master/README.md#L31).
*   **ICCP TASE.2**: Server (`iccpserver`) and client (`iccpclient`) protocol drivers for inter-control center data exchange [README.md:23](https://github.com/riclolsen/json-scada/blob/master/README.md#L23).

Sources: [README.md:22-31](https://github.com/riclolsen/json-scada/blob/master/README.md#L22-L31), [platform-windows/release_notes.txt:142-143](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L142-L143), [.agents/skills/protocol-driver-development/SKILL.md:14-51](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L14-L51)

### IIoT and Cloud Integration
*   **MQTT & Sparkplug B**: Acts as a Sparkplug Primary SCADA host via `mqttsparkplugclient`, managing `NBIRTH`, `NDEATH`, `DBIRTH`, `DDEATH`, and `DATA` payloads [README.md:27-28](https://github.com/riclolsen/json-scada/blob/master/README.md#L27-L28).
*   **Telegraf**: Integration with InfluxData Telegraf via `telegraf_listener` for system-level telemetry [platform-windows/release_notes.txt:33](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L33).

Sources: [README.md:27-28](https://github.com/riclolsen/json-scada/blob/master/README.md#L27-L28), [platform-windows/release_notes.txt:33](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L33)

### Protocol Driver Interaction Model
The following diagram maps protocol driver runtime classes and data buffers to internal database collections, bridging natural language concepts to concrete code entities.

Title: Protocol Driver to MongoDB Entity Mapping
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        NLP1["ProtocolDriverAcquisitionNode"]
        NLP2["DatabaseChangeStreamProcessor"]
    end

    subgraph "CodeEntitySpace"
        A["DriverClassInstance"]
        B["ProtocolSpecificHandler"]
        C["ProcessMongoUpdateLoop"]
        D["ValuesQueueInternalBuffer"]
        E["realtimeData"]
        F["commandsQueue"]
        G["protocolConnections"]
    end

    NLP1 --> A
    NLP2 --> C
    A -->|"EnqueuesData"| D
    B -->|"EnqueuesData"| D
    D -->|"BulkWrite"| C
    C -->|"UpdateSourceDataUpdate"| E
    F -->|"ChangeStreamWatch"| A
    G -->|"ConfigurationLookup"| A
```
Sources: [README.md:57-79](https://github.com/riclolsen/json-scada/blob/master/README.md#L57-L79), [.agents/skills/protocol-driver-development/SKILL.md:14-29](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L14-L29)

## Scalability and Deployment

### Horizontal Scalability
JSON-SCADA scales horizontally from edge devices to enterprise control centers [README.md:64-65](https://github.com/riclolsen/json-scada/blob/master/README.md#L64-L65):
*   **MongoDB Sharding**: Distributes real-time collections (`realtimeData`, `soeData`) across database clusters to support hundreds of thousands of active tags [README.md:63-64](https://github.com/riclolsen/json-scada/blob/master/README.md#L63-L64).
*   **Redundancy Control**: Protocol drivers implement active/standby failover mechanisms utilizing heartbeat tracking inside shared MongoDB metadata collections [README.md:65](https://github.com/riclolsen/json-scada/blob/master/README.md#L65), [.agents/skills/protocol-driver-development/SKILL.md:16-18](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L16-L18).

### Multi-Platform Support
*   **OS Support**: Native deployment packages for Windows (10/11, Server 2019+) and Linux distributions (RHEL 9, Ubuntu 24.04) [platform-windows/release_notes.txt:115-120](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L115-L120).
*   **Architecture**: Portable across x86-64 and ARM64 architectures, enabling lightweight hardware (such as a Raspberry Pi) to serve as a secure edge acquisition node [README.md:18-21, 65](https://github.com/riclolsen/json-scada/blob/master/README.md#L18-L21).
*   **Containerization**: Standardized Docker Compose configurations for containerized staging and production clusters [README.md:50-54](https://github.com/riclolsen/json-scada/blob/master/README.md#L50-L54).

Sources: [README.md:18-21](https://github.com/riclolsen/json-scada/blob/master/README.md#L18-L21), [README.md:50-65](https://github.com/riclolsen/json-scada/blob/master/README.md#L50-L65), [platform-windows/release_notes.txt:115-120](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L115-L120), [.agents/skills/protocol-driver-development/SKILL.md:16-18](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L16-L18)

## Visualization and HMI
*   **SVG HMI**: Built on an Inkscape-based synoptic editor (`Inkscape+SAGE`) that compiles SVG screens into high-performance, animated HTML5 runtime displays [README.md:75](https://github.com/riclolsen/json-scada/blob/master/README.md#L75), [platform-windows/release_notes.txt:34-36](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L34-L36).
*   **Grafana Integration**: Native integration with Grafana backed by PostgreSQL and TimescaleDB for advanced timeseries trending and operational dashboards [README.md:14-16, 76](https://github.com/riclolsen/json-scada/blob/master/README.md#L14-L16).
*   **Admin UI**: Vue.js-driven administration interface (`src/AdminUI/src/App.vue`) providing real-time process monitoring, point configuration management, theme controls, and user administration [src/AdminUI/src/App.vue:3-50](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L3-L50).
*   **Internationalization (i18n)**: Comprehensive multi-language support across 13+ locales via JSON message dictionaries [src/AdminUI/src/App.vue:151-165](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L151-L165).

Sources: [README.md:14-16](https://github.com/riclolsen/json-scada/blob/master/README.md#L14-L16), [README.md:75-76](https://github.com/riclolsen/json-scada/blob/master/README.md#L75-L76), [platform-windows/release_notes.txt:34-36](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L34-L36), [src/AdminUI/src/App.vue:3-165](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L3-L165)

## Security and RBAC
*   **Role-Based Access Control (RBAC)**: Fine-grained permissions enforcing authorized command issuance, alarm acknowledgments, and administrative changes via `userRights` and `isAdmin` computed properties [src/AdminUI/src/App.vue:144-150](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L144-L150).
*   **Transport Security**: End-to-end TLS/SSL encryption across remote protocol drivers and HTTPS web proxy gateways [README.md:65](https://github.com/riclolsen/json-scada/blob/master/README.md#L65), [platform-windows/release_notes.txt:88-89](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L88-L89).
*   **One-Way Replication**: Secure air-gapped data propagation via dedicated `mongofw` and `mongowr` synchronization services [README.md:85](https://github.com/riclolsen/json-scada/blob/master/README.md#L85).
*   **Authentication**: JWT-backed sessions with LDAP/Active Directory integration managed through `src/AdminUI/src/App.vue` [src/AdminUI/src/App.vue:120-185](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L120-L185).

Sources: [README.md:65](https://github.com/riclolsen/json-scada/blob/master/README.md#L65), [README.md:85](https://github.com/riclolsen/json-scada/blob/master/README.md#L85), [platform-windows/release_notes.txt:88-89](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L88-L89), [src/AdminUI/src/App.vue:120-185](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L120-L185)

## Advanced Features
*   **Calculations Engine**: Real-time arithmetic and logical rule evaluation executed against active supervisory tags [README.md:67](https://github.com/riclolsen/json-scada/blob/master/README.md#L67).
*   **Alarm & Event Processing**: Event-driven change stream processing via `cs_data_processor` for instantaneous alarm limit evaluation and Sequence of Events (SOE) logging [README.md:59-61](https://github.com/riclolsen/json-scada/blob/master/README.md#L59-L61).
*   **AI and MCP Integration**: Features a Model Context Protocol server (`src/mcp-json-scada-db`) exposing structured tools for AI coding assistants to inspect database collections, query tag states, and execute operational commands [README.md:79](https://github.com/riclolsen/json-scada/blob/master/README.md#L79).

Title: AI and MCP Integration Flow
```mermaid
graph LR
    subgraph "NaturalLanguageSpace"
        AS["AICodingAssistantClient"]
    end

    subgraph "CodeEntitySpace"
        MCP["ModelContextProtocolServer"]
        Tools["McpToolsHealthAndStatus"]
        DB["MongoDBJsonScada"]
    end

    AS <-->|"JSONRPC over stdio"| MCP
    MCP --> Tools
    Tools -->|"MongoDB Driver Queries"| DB
```
Sources: [README.md:59-79](https://github.com/riclolsen/json-scada/blob/master/README.md#L59-L79)

---
