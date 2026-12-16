# Protocol Drivers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/protocol-driver-development/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md)
- [platform-linux/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-linux/AGENTS.md)
- [platform-linux/install-lib.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh)
- [platform-rhel/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/AGENTS.md)
- [platform-rhel/inkscape-plus-sage.sh](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/inkscape-plus-sage.sh)
- [platform-rhel/json-scada-install.sh](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh)
- [platform-rhel/nodered_runtime.ini](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/nodered_runtime.ini)
- [platform-rhel/server_realtime_auth.ini](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/server_realtime_auth.ini)
- [src/server_realtime_auth/app/services/process-manager/driver-catalog.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js)

</details>



Protocol drivers form the data acquisition and distribution infrastructure of JSON-SCADA, bridging external industrial communication protocols and internal database collections [.agents/skills/protocol-driver-development/SKILL.md:10-24](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L10-L24). They operate as independent OS processes communicating via MongoDB, supporting horizontal scalability and high availability across distributed nodes [.agents/skills/protocol-driver-development/SKILL.md:15-21](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L15-L21).

Sources: [.agents/skills/protocol-driver-development/SKILL.md:10-24](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L10-L24)

---

## Driver Lifecycle and Redundancy

The lifecycle and execution state of each driver instance are governed by configuration documents stored in the `protocolDriverInstances` and `protocolConnections` MongoDB collections [.agents/skills/protocol-driver-development/SKILL.md:86-113](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L86-L113). The process manager catalog coordinates valid binaries, scripts, and runtime arguments [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:18-37](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L18-L37).

- **Active/Standby Failover**: Instances use `nodeNames` to restrict which hosts run them, tracking leadership via `activeNodeName` [.agents/skills/protocol-driver-development/SKILL.md:94-95](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L94-L95).
- **Keep-Alive Heartbeat**: The active node updates `activeNodeKeepAliveTimeTag`. Standby nodes take over if this heartbeat expires [.agents/skills/protocol-driver-development/SKILL.md:95-96](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L95-L96).
- **Process Catalog**: The `driver-catalog.js` file maintains the whitelist of manageable executables and script paths [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:40-213](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L40-L213).

Title: "Driver Redundancy and Lifecycle State Architecture"
```mermaid
graph TD
    subgraph "DatabaseSpace"
        PDI["protocolDriverInstances"]
        PC["protocolConnections"]
    end

    subgraph "ProcessManager"
        Cat["src/server_realtime_auth/app/services/process-manager/driver-catalog.js"]
    end

    subgraph "DriverProcessSpace"
        Proc["DriverProcess"]
    end

    Cat -- "Spawns" --> Proc
    Proc -- "MonitorsAndUpdates" --> PDI
    Proc -- "ReadsLinks" --> PC
```
Sources: [.agents/skills/protocol-driver-development/SKILL.md:86-113](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L86-L113), [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:18-213](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L18-L213)

---

## Data Exchange Pattern and Configuration Model

Drivers utilize standardized MongoDB structures to interface with real-time data and system commands [.agents/skills/protocol-driver-development/SKILL.md:15-23](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L15-L23). Client drivers inject raw telemetry into `sourceDataUpdate`, leaving calculations and alarm evaluation to downstream processors like `src/cs_data_processor/cs_data_processor.js` [.agents/skills/protocol-driver-development/SKILL.md:25-29](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L25-L29). Commands flow through `commandsQueue` for execution [.agents/skills/protocol-driver-development/SKILL.md:22-23](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L22-L23).

Title: "Driver Data Ingestion and Command Queue Flow"
```mermaid
sequenceDiagram
    participant Device as "FieldDevice"
    participant Driver as "DriverProcess"
    participant RT as "realtimeData"
    participant CQ as "commandsQueue"

    Device->>Driver: "ProtocolPayload"
    Driver->>RT: "Update sourceDataUpdate"
    CQ->>Driver: "CommandDocument"
    Driver->>Device: "ProtocolCommand"
```
Sources: [.agents/skills/protocol-driver-development/SKILL.md:15-29](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L15-L29)

---

## Protocol Driver Families

JSON-SCADA includes a comprehensive suite of protocol drivers organized into specialized client and server modules. Detailed documentation for each protocol family is maintained in the following child pages:

* **5.1 [IEC 60870-5-104 Client/Server](/riclolsen/json-scada/wiki/IEC-60870-5-104-Client-Server)**: Document IEC 104 protocol driver including client/server modes, link addressing, ASDU types, command execution, and configuration parameters [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:43-54](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L43-L54). For details, see [IEC 60870-5-104 Client/Server](/riclolsen/json-scada/wiki/IEC-60870-5-104-Client-Server).
* **5.2 [OPC-UA Client/Server](/riclolsen/json-scada/wiki/OPC-UA-Client-Server)**: Comprehensive guide to OPC-UA driver including auto-tag creation, namespace browsing, subscription management, certificate handling, and command execution [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:109-121](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L109-L121). For details, see [OPC-UA Client/Server](/riclolsen/json-scada/wiki/OPC-UA-Client-Server).
* **5.3 [DNP3 Client/Server](/riclolsen/json-scada/wiki/DNP3-Client-Server)**: Document DNP3 protocol driver including client/server modes, class scans, unsolicited responses, TLS security, and address mapping [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:67-78](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L67-L78). For details, see [DNP3 Client/Server](/riclolsen/json-scada/wiki/DNP3-Client-Server).
* **5.4 [MQTT-Sparkplug Driver](/riclolsen/json-scada/wiki/MQTT-Sparkplug-Driver)**: Detail MQTT-Sparkplug B driver including device birth/death certificates, metric handling, auto-tag creation, topic filtering, and scripted payloads [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:103-108](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L103-L108). For details, see [MQTT-Sparkplug Driver](/riclolsen/json-scada/wiki/MQTT-Sparkplug-Driver).
* **5.5 [PLC and Industrial Protocols](/riclolsen/json-scada/wiki/PLC-and-Industrial-Protocols)**: Cover PLC4X (Modbus, S7, Allen-Bradley), IEC 61850, PLCTags, and IEC 60870-5-101 drivers [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:55-88](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L55-L88). For details, see [PLC and Industrial Protocols](/riclolsen/json-scada/wiki/PLC-and-Industrial-Protocols).
* **5.6 [Telegraf Integration](/riclolsen/json-scada/wiki/Telegraf-Integration)**: Explain Telegraf metrics collection, UDP listener, and integration with system monitoring [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:149-154](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L149-L154). For details, see [Telegraf Integration](/riclolsen/json-scada/wiki/Telegraf-Integration).
* **5.7 [Other Protocol Drivers](/riclolsen/json-scada/wiki/Other-Protocol-Drivers)**: Document additional drivers including ONVIF cameras, OPC-DA client, and i104m monitor [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:122-135](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L122-L135). For details, see [Other Protocol Drivers](/riclolsen/json-scada/wiki/Other-Protocol-Drivers).

Sources: [src/server_realtime_auth/app/services/process-manager/driver-catalog.js:43-154](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/driver-catalog.js#L43-L154)

---
