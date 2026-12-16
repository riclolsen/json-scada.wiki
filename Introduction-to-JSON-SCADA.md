# Introduction to JSON-SCADA

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/riclolsen/json-scada/blob/master/README.md)
- [docs/JSON-SCADA_Arquitecture.txt](https://github.com/riclolsen/json-scada/blob/master/docs/JSON-SCADA_Arquitecture.txt)
- [index.md](https://github.com/riclolsen/json-scada/blob/master/index.md)
- [platform-windows/json-scada.nsi](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi)
- [platform-windows/release_notes.txt](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt)
- [src/AdminUI/public/release_notes.txt](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/public/release_notes.txt)
- [src/AdminUI/src/App.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue)

</details>



JSON-SCADA is a portable and scalable SCADA/EMS/IIoT-I4.0 platform centered around the **MongoDB** database server [README.md:5-8](https://github.com/riclolsen/json-scada/blob/master/README.md#L5-L8). Its primary purpose is to provide an easy-to-use, fully-featured industrial automation and monitoring environment by leveraging mainstream open-source IT infrastructure and modern web technologies [README.md:38-41](https://github.com/riclolsen/json-scada/blob/master/README.md#L38-L41).

As a parent overview page, this document outlines the core platform philosophy, technology stack, target use cases, and high-level architecture. Detailed specifications regarding its features and system requirements are delegated to its child pages.

### Core Philosophy and Technology Stack
The platform's architecture is built around **JSON** from the bottom up, facilitating seamless integration with modern web stacks and AI-assisted development tools [README.md:70-73](https://github.com/riclolsen/json-scada/blob/master/README.md#L70-L73). By utilizing MongoDB Change Streams, JSON-SCADA implements an event-based asynchronous data processing model [README.md:56-57](https://github.com/riclolsen/json-scada/blob/master/README.md#L56-L57) that eliminates the need for complex proprietary message brokers in core data routing.

The technology stack integrates high-performance components:
*   **Real-time Core & Config Store:** MongoDB 8.0+ [README.md:13](https://github.com/riclolsen/json-scada/blob/master/README.md#L13), [README.md:55](https://github.com/riclolsen/json-scada/blob/master/README.md#L55).
*   **Historian & Long-term Storage:** PostgreSQL 18 with TimescaleDB 2.0 [README.md:14-15](https://github.com/riclolsen/json-scada/blob/master/README.md#L14-L15).
*   **Backend & Drivers Runtime:** Node.js 24+, Go 1.26+, and .NET 8.0 [README.md:9-11](https://github.com/riclolsen/json-scada/blob/master/README.md#L9-L11).
*   **Visualization:** Grafana 13+ and HTML5/SVG web interfaces [README.md:16](https://github.com/riclolsen/json-scada/blob/master/README.md#L16), [README.md:63](https://github.com/riclolsen/json-scada/blob/master/README.md#L63).

Sources: [README.md:5-73](https://github.com/riclolsen/json-scada/blob/master/README.md#L5-L73)

### Target Use Cases
JSON-SCADA is deployed across diverse industrial environments, supporting scenarios such as:
*   **Protocol Gateways & Secure Air-Gapping:** Acting as a protocol translator or secure 1-way air-gapped replication node using data diodes [README.md:76-78](https://github.com/riclolsen/json-scada/blob/master/README.md#L76-L78).
*   **Local Station HMI:** Providing local operational interfaces for high-voltage substations up to 230kV [README.md:78](https://github.com/riclolsen/json-scada/blob/master/README.md#L78), [README.md:92](https://github.com/riclolsen/json-scada/blob/master/README.md#L92).
*   **Control Center SCADA:** Scaling to manage large regional networks comprising over 90,000 tags across multiple remote terminal units [README.md:79](https://github.com/riclolsen/json-scada/blob/master/README.md#L79), [README.md:90](https://github.com/riclolsen/json-scada/blob/master/README.md#L90).
*   **IIoT and Big Data Concentrators:** Collecting metrics via Telegraf and MQTT/Sparkplug B for edge processing and digital transformation initiatives [README.md:66](https://github.com/riclolsen/json-scada/blob/master/README.md#L66), [README.md:82-87](https://github.com/riclolsen/json-scada/blob/master/README.md#L82-L87).

Sources: [README.md:66](https://github.com/riclolsen/json-scada/blob/master/README.md#L66), [README.md:76-92](https://github.com/riclolsen/json-scada/blob/master/README.md#L76-L92)

---

## System Overview Diagram

The following diagram illustrates the high-level interaction between external industrial assets, core database layers, visualization tools, and application services within JSON-SCADA.

**JSON-SCADA Component Connectivity**
```mermaid
graph TD
    subgraph External_Entities
        RTU["RTU_PLC_Devices"] -- "IEC104/DNP3/Modbus" --> DRV["Protocol_Drivers"]
        IOT["IoT_MQTT_Sensors"] -- "Sparkplug_B" --> DRV
        WEB["Operator_Browsers"] -- "HTTPS/JWT" --> NGINX["Webserver_Nginx"]
    end

    subgraph JSON_SCADA_Core
        NGINX --> AUTH["server_realtime_auth"]
        DRV <--> MDB["MongoDB_Realtime_Core"]
        AUTH <--> MDB

        MDB -- "Change_Streams" --> PROC["cs_data_processor"]
        PROC --> PG["PostgreSQL_TimescaleDB"]

        GRAF["Grafana_Service"] --> PG
    end

    subgraph Engineering
        SAGE["Inkscape_plus_SAGE"] --> NGINX
    end
```
Sources: [README.md:55-70](https://github.com/riclolsen/json-scada/blob/master/README.md#L55-L70)

---

## Code Entity Mapping

The following diagrams bridge natural language functional concepts to their exact code entities and service directories within the codebase repository.

**Functional to Code Mapping**
```mermaid
graph LR
    subgraph Code_Entity_Space
        S_AUTH["src/server_realtime_auth"]
        CS_PROC["src/cs_data_processor"]
        CALC["src/calculations"]
        DRV_104["src/iec60870-5/cmd/iec104client"]
        DRV_MQTT["src/mqtt-sparkplug"]
        ADMIN["src/AdminUI"]
    end

    subgraph Natural_Language_Space
        API["Authentication_and_Realtime_API"] --- S_AUTH
        ALARM["Alarm_and_Quality_Processing"] --- CS_PROC
        LOGIC["Calculations_Engine"] --- CALC
        IEC["IEC_60870-5-104_Driver"] --- DRV_104
        SPB["Sparkplug_B_Driver"] --- DRV_MQTT
        CONFIG["Web_Configuration_Interface"] --- ADMIN
    end
```
Sources: [README.md:111-114](https://github.com/riclolsen/json-scada/blob/master/README.md#L111-L114), [src/AdminUI/src/App.vue:1-5](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L1-L5)

**Data Acquisition and Processing Pipeline Code Mapping**
```mermaid
graph LR
    subgraph Code_Entity_Space
        DATAPROC["src/cs_data_processor"]
        GOPROC["src/cs_data_processor-go"]
        GOCOM["src/go-common"]
        HISTPROC["src/process_hist"]
        RTDATAPROC["src/process_rtdata"]
    end

    subgraph Natural_Language_Space
        JS_ENGINE["NodeJS_Change_Stream_Processor"] --- DATAPROC
        GO_ENGINE["Golang_High_Performance_Processor"] --- GOPROC
        SHARED_LIB["Shared_Go_Driver_Libraries"] --- GOCOM
        HIST_WRITER["Historical_Data_Archiver"] --- HISTPROC
        RT_WRITER["Realtime_Data_Sync"] --- RTDATAPROC
    end
```
Sources: [README.md:108-118](https://github.com/riclolsen/json-scada/blob/master/README.md#L108-L118)

---

## Key Subsystems

### [Key Features and Capabilities](/riclolsen/json-scada/wiki/Key-Features-and-Capabilities)
JSON-SCADA offers broad industrial protocol support, horizontal scalability through MongoDB sharding, multi-platform deployment (Linux, Windows, Docker), web-based HMI visualization, and robust security features [README.md:22-32](https://github.com/riclolsen/json-scada/blob/master/README.md#L22-L32), [README.md:60-64](https://github.com/riclolsen/json-scada/blob/master/README.md#L60-L64).

For full details on protocol drivers, scalability limits, and visualization tooling, see [Key Features and Capabilities](/riclolsen/json-scada/wiki/Key-Features-and-Capabilities).

Sources: [README.md:22-32](https://github.com/riclolsen/json-scada/blob/master/README.md#L22-L32), [README.md:60-64](https://github.com/riclolsen/json-scada/blob/master/README.md#L60-L64)

### [System Requirements](/riclolsen/json-scada/wiki/System-Requirements)
The platform is designed for portability across 64-bit architectures on Windows and Linux (including ARM64 edge devices like Raspberry Pi) [README.md:18-21](https://github.com/riclolsen/json-scada/blob/master/README.md#L18-L21), [README.md:61](https://github.com/riclolsen/json-scada/blob/master/README.md#L61). Minimum hardware specifications scale according to deployment size, ranging from lightweight edge nodes to robust control center servers.

For specific hardware guidelines, operating system compatibility matrix, and software prerequisites across deployment targets, see [System Requirements](/riclolsen/json-scada/wiki/System-Requirements).

Sources: [README.md:18-21](https://github.com/riclolsen/json-scada/blob/master/README.md#L18-L21), [README.md:61](https://github.com/riclolsen/json-scada/blob/master/README.md#L61), [platform-windows/release_notes.txt:111-125](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L111-L125)

---
