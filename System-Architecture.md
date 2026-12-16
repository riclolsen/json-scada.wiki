# System Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/JSON-SCADA-Architecture.svg](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA-Architecture.svg)
- [docs/JSON-SCADA_Arquitecture.txt](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt)
- [docs/JSON-SCADA_Connections.drawio](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Connections.drawio)
- [docs/JSON-SCADA_Connections.png](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Connections.png)
- [src/telegraf-listener/README.md](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md)
- [src/telegraf-listener/index.js](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js)
- [src/telegraf-listener/package.json](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/package.json)

</details>



The purpose of this page is to explain the overall system architecture of the `{json:scada}` platform, including its layered design, database-centric microservices approach, and component interactions [src/telegraf-listener/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L5).

The platform is built on a modular, layered microservices architecture designed for horizontal scalability and high availability [src/telegraf-listener/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L5). It leverages MongoDB as a central real-time data bus and configuration store, while utilizing PostgreSQL with TimescaleDB for long-term historical data storage and advanced analytics [docs/JSON-SCADA_Arquitecture.txt:80-81](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt#L80-L81).

Sources: [src/telegraf-listener/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L5), [docs/JSON-SCADA_Arquitecture.txt:80-81](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt#L80-L81)

## High-Level Component Overview

The system is composed of several independent processes that interact through the database layer [src/telegraf-listener/index.js:77-80](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L77-L80). This database-centric approach allows for flexibility, enabling components to be written in different languages and distributed across multiple servers or containers [docs/JSON-SCADA_Arquitecture.txt:58-90](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt#L58-L90).

### Core Architecture Diagram
This diagram illustrates the relationship between primary code entities and physical storage, bridging system concepts to file definitions.

```mermaid
graph TD
    subgraph ExternalSources["External_Sources"]
        RTU["RTU_PLC_Devices"]
        MQTT["MQTT_Brokers"]
        NetInfra["Network_Infrastructure"]
    end

    subgraph DataAcquisitionLayer["Data_Acquisition_Layer"]
        D_IEC104["iec104client"]
        D_DNP3["DNP3Client"]
        D_MQTT["mqtt-sparkplug"]
        D_OPCUA["OPC-UA-Client"]
        D_Telegraf["telegraf-listener"]
    end

    subgraph CentralDataBus["Central_Data_Bus"]
        DB_M["MongoDB_realtimeData"]
    end

    subgraph ProcessingLayer["Processing_Layer"]
        P_CS["cs_data_processor"]
        P_CALC["calculations"]
    end

    subgraph StorageVisualization["Storage_and_Visualization"]
        DB_P["PostgreSQL_TimescaleDB_hist"]
        G_UI["Grafana"]
        S_AUTH["server_realtime_auth"]
    end

    RTU --> D_IEC104
    RTU --> D_DNP3
    RTU --> D_OPCUA
    MQTT --> D_MQTT
    NetInfra --> D_Telegraf

    D_IEC104 --> DB_M
    D_DNP3 --> DB_M
    D_MQTT --> DB_M
    D_OPCUA --> DB_M
    D_Telegraf --> DB_M

    DB_M --> P_CS
    P_CS --> DB_M
    P_CS --> DB_P

    DB_M <--> P_CALC
    DB_P --> G_UI
    DB_M <--> S_AUTH
```
Sources: [src/telegraf-listener/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L5), [docs/JSON-SCADA_Arquitecture.txt:58-90](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt#L58-L90)

### Microservices Communication Map
This diagram maps natural language service categories directly to executable code entities and binaries across the codebase.

```mermaid
graph LR
    subgraph NaturalLanguageSpace["System_Domains"]
        API["Realtime_API_and_Auth"]
        Proc["Data_and_Calculation_Processors"]
        Drivers["Protocol_Drivers"]
    end

    subgraph CodeEntitySpace["Code_Artifacts_and_Binaries"]
        S_AUTH["server_realtime_auth"]
        P_CS["cs_data_processor"]
        P_CALC["calculations"]
        D_MOD["modbus-client"]
        D_TEL["telegraf-listener"]
    end

    API --> S_AUTH
    Proc --> P_CS
    Proc --> P_CALC
    Drivers --> D_MOD
    Drivers --> D_TEL
```
Sources: [docs/JSON-SCADA_Arquitecture.txt:60-90](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt#L60-L90), [src/telegraf-listener/index.js:22-28](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L22-L28)

## Layered Design

### 1. Data Acquisition Layer (Protocol Drivers)
Protocol drivers function as edge nodes that translate industrial protocols into a unified JSON format, writing raw updates to the `realtimeData` collection [src/telegraf-listener/README.md:3-14](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L14). Drivers exist for IEC 60870-5-104, DNP3, OPC-UA, MQTT Sparkplug-B, Modbus, and Telegraf metrics [src/telegraf-listener/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L5), [src/telegraf-listener/index.js:22-39](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L22-L39).
For details on data ingestion paths, see [Data Flow Architecture](/riclolsen/json-scada/wiki/Data-Flow-Architecture).

### 2. Real-Time Processing Layer
The `cs_data_processor` service monitors MongoDB Change Streams for updates, performing engineering unit conversion, alarm detection against limits, sequence of events (SOE) generation, and historian batch preparation [src/telegraf-listener/index.js:126-127](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L126-L127).
For details, see [Data Flow Architecture](/riclolsen/json-scada/wiki/Data-Flow-Architecture) and [Data Processors](/riclolsen/json-scada/wiki/Data-Processors).

### 3. Central Data Bus (MongoDB)
MongoDB acts as the source of truth for real-time states (`realtimeData`), configurations (`protocolConnections`), and command queues (`commandsQueue`) [src/telegraf-listener/index.js:77-84](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L77-L84), [src/telegraf-listener/README.md:43-56](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L43-L56).
For complete field definitions, see [Database Schema](/riclolsen/json-scada/wiki/Database-Schema).

### 4. Historian Layer (PostgreSQL/TimescaleDB)
Long-term data is stored in TimescaleDB hypertables, enabling efficient time-series queries and seamless Grafana integration [docs/JSON-SCADA_Arquitecture.txt:80-85](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt#L80-L85).
For details, see [Historian and Data Retention](/riclolsen/json-scada/wiki/Historian-and-Data-Retention).

### 5. Visualization and API Layer
The `server_realtime_auth` service provides a unified API for the Web HMI and AdminUI, handling JWT authentication, role-based access control, and reverse proxying [docs/JSON-SCADA_Arquitecture.txt:60-61](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt#L60-L61).
For authentication details, see [Security Model](/riclolsen/json-scada/wiki/Security-Model).

Sources: [src/telegraf-listener/index.js:77-127](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L77-L127), [src/telegraf-listener/README.md:3-56](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L56), [docs/JSON-SCADA_Arquitecture.txt:58-90](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt#L58-L90)

---

## Component Interaction and Redundancy

The system maintains high availability through distributed redundancy mechanisms where services and protocol drivers register their operational status in collections such as `protocolDriverInstances` [src/telegraf-listener/README.md:43-57](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L43-L57).

| Entity | Code Reference | Responsibility |
| :--- | :--- | :--- |
| **Telegraf Listener Driver** | [src/telegraf-listener/index.js:22-28](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L22-L28) | Listens on UDP for JSON-formatted metrics and updates real-time data. |
| **Driver Configuration** | [src/telegraf-listener/README.md:45-65](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L45-L65) | Manages instance registration, node names, and active state tracking. |
| **Connection Configuration** | [src/telegraf-listener/README.md:68-81](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L68-L81) | Defines binding addresses, IP filters, and auto-tag creation parameters. |

For failover configuration details, see [Redundancy and High Availability](/riclolsen/json-scada/wiki/Redundancy-and-High-Availability).

Sources: [src/telegraf-listener/index.js:22-28](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L22-L28), [src/telegraf-listener/README.md:43-81](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L43-L81)

---

## Detailed Architecture Sub-topics

- **[Data Flow Architecture](/riclolsen/json-scada/wiki/Data-Flow-Architecture)**: Detailed path from field devices through protocol drivers to database change streams, processing layers, and visualization UIs. For complete details, see the child page.
- **[Database Schema](/riclolsen/json-scada/wiki/Database-Schema)**: Field-level definitions and collection relationships for `realtimeData`, `soeData`, `commandsQueue`, and the PostgreSQL `hist` hypertable. For complete details, see the child page.
- **[Security Model](/riclolsen/json-scada/wiki/Security-Model)**: Authentication mechanisms (JWT, LDAP), role-based access control (RBAC), API security, and protocol-level security (TLS). For complete details, see the child page.
- **[Redundancy and High Availability](/riclolsen/json-scada/wiki/Redundancy-and-High-Availability)**: Active/standby failover logic, heartbeat mechanisms, and multi-node orchestration via `protocolDriverInstances`. For complete details, see the child page.

Sources: [src/telegraf-listener/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/README.md#L3-L5), [src/telegraf-listener/index.js:77-80](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/index.js#L77-L80)

---
