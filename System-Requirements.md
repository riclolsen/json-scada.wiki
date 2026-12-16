# System Requirements

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/json-scada-docker-ha/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/json-scada-docker-ha/SKILL.md)
- [.dockerignore](https://github.com/riclolsen/json-scada/blob/master/.dockerignore)
- [AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md)
- [Dockerfile](https://github.com/riclolsen/json-scada/blob/master/Dockerfile)
- [Dockerfile.percona](https://github.com/riclolsen/json-scada/blob/master/Dockerfile.percona)
- [compile-docker/docker-compose.yaml](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml)
- [docs/docker_image.md](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md)
- [docs/install.md](https://github.com/riclolsen/json-scada/blob/master/docs/install.md)
- [platform-linux/build.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/build.sh)
- [platform-ubuntu/json-scada-install.sh](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh)
- [platform-ubuntu/mcp_server.ini](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/mcp_server.ini)
- [platform-windows/build.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/build.bat)
- [platform-windows/buildupd.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/buildupd.bat)
- [src/server_realtime_auth/app/controllers/processManagement.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/processManagement.controller.js)
- [src/server_realtime_auth/app/services/process-manager/exec.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/exec.js)
- [src/server_realtime_auth/app/services/process-manager/index.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/index.js)
- [src/server_realtime_auth/app/services/process-manager/supervisor.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/supervisor.js)
- [supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf)

</details>



This document specifies the hardware, software, network, and runtime dependencies required for deploying and operating the JSON-SCADA platform across Windows, Linux, and Docker environments. JSON-SCADA is designed as a modular SCADA/IIoT system capable of scaling from edge devices to high-availability distributed enterprise server clusters utilizing MongoDB and PostgreSQL with TimescaleDB.

Sources: [docs/install.md:1-12](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L1-L12)

---

## Hardware Specifications

JSON-SCADA resource consumption is driven primarily by database disk I/O (historian logging and real-time state mutations) and memory allocation (MongoDB WiredTiger storage engine cache and Node.js process heaps).

### Minimum Specifications (Edge / Small Systems)
*   **CPU:** Dual-core x86_64 or ARM64. [docs/install.md:5-10](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L5-L10)
*   **RAM:** 8 GB. [docs/install.md:17](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L17)
*   **Storage:** 15 GB free disk space. [docs/install.md:17](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L17)
*   **Instruction Set:** x86 processors require AVX instruction support for MongoDB compatibility. [docs/install.md:15-16](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L15-L16)

Sources: [docs/install.md:5-17](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L5-L17)

### Recommended Specifications (High Performance)
Recommended for central control rooms or large-scale nodes managing > 50,000 tags.
*   **CPU:** Modern Intel Xeon, AMD EPYC, or Threadripper (8+ cores). [docs/install.md:20-21](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L20-L21)
*   **RAM:** 32 GB or greater. [docs/install.md:23](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L23)
*   **Storage (MongoDB):** Dedicated 512GB+ NVMe SSD formatted with XFS on Linux, configured in RAID-1 mirror. [docs/install.md:25](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L25)
*   **Storage (PostgreSQL):** Dedicated 1TB+ NVMe SSD configured in RAID-1 mirror. [docs/install.md:27](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L27)

Sources: [docs/install.md:20-27](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L20-L27)

### High Availability and Clustering
*   **MongoDB Replica Set:** At least 3 nodes (or 2 nodes + 1 arbiter) configured to support MongoDB Change Streams (`$changeStream`). [docs/install.md:28-29](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L28-L29)
*   **PostgreSQL Replication:** Dual-server configuration with streaming replication. [docs/install.md:31](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L31)
*   **Massive Deployments:** Systems exceeding 200,000 tags require a MongoDB Sharded Cluster architecture (`mongos`, config servers, and shard replica sets). [docs/install.md:33](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L33)

Sources: [docs/install.md:28-33](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L28-L33)

---

## Software and Operating System Requirements

JSON-SCADA provides native OS packages, scripted installation tooling for enterprise Linux distributions, and containerized deployment models.

| Deployment Target | Supported Versions | Installation Mechanism / Scripts |
| :--- | :--- | :--- |
| **Windows** | Windows 10/11, Windows Server 2019+ (x86_64) | NSIS Installer [docs/install.md:5](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L5) |
| **Red Hat Enterprise Linux / Rocky / Alma** | RHEL 9/10, Rocky Linux, AlmaLinux, Oracle Linux | Scripted installation (`platform-rhel/json-scada-install.sh`) [docs/install.md:7-8](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L7-L8) |
| **Ubuntu Linux** | Ubuntu 24.04 LTS, Ubuntu 26.04 LTS | Scripted installation (`platform-ubuntu/json-scada-install.sh`) [docs/install.md:7-8](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L7-L8), [platform-ubuntu/json-scada-install.sh:3-11](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L3-L11) |
| **Docker / OCI** | Any container runtime (Docker, Podman) | `compile-docker/docker-compose.yaml` [compile-docker/docker-compose.yaml:1-52](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L1-L52) |

Sources: [docs/install.md:5-12](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L5-L12), [compile-docker/docker-compose.yaml:1-52](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L1-L52), [platform-ubuntu/json-scada-install.sh:3-11](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L3-L11)

### Runtime Prerequisites & Toolchains
When compiling from source or executing manual deployments, specific compiler and runtime versions are enforced:
*   **Node.js:** Version 24 (Node 22/24 used in container compilation and runtime services). [Dockerfile:47-51](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L47-L51), [compile-docker/docker-compose.yaml:73](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L73)
*   **Go:** Version 1.27.1 (enforced via workspace configurations and install scripts). [Dockerfile:54](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L54), [platform-ubuntu/json-scada-install.sh:123](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L123)
*   **Microsoft .NET SDK:** Version 8.0+ / 10.0+ (for OPC-DA and modern C# components). [platform-linux/build.sh:4-6](https://github.com/riclolsen/json-scada/blob/master/platform-linux/build.sh#L4-L6)
*   **OpenJDK / Maven:** JDK 21+ / Maven for Java-based components. [Dockerfile:28-29](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L28-L29), [platform-ubuntu/json-scada-install.sh:113](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L113)
*   **Database Runtimes:** MongoDB 8.0+ and PostgreSQL 18 with TimescaleDB extension. [platform-ubuntu/json-scada-install.sh:150-162](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L150-L162), [supervisord.conf:11-37](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L11-L37)

Sources: [Dockerfile:28-54](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L28-L54), [compile-docker/docker-compose.yaml:73](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L73), [platform-ubuntu/json-scada-install.sh:113-162](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L113-L162), [supervisord.conf:11-37](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L11-L37)

---

## Network and Port Requirements

Inter-service communication, HMI display rendering, and protocol driver connections rely on specific TCP and UDP ports.

### Core Architecture Ports
| Port | Protocol | Service / Component | Description |
| :--- | :--- | :--- | :--- |
| **80 / 443** | TCP | `nginx` | Reverse proxy for Web HMI, AdminUI, and dashboards [docs/install.md:43-45](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L43-L45) |
| **27017** | TCP | `mongod` | Real-time database engine connection port [docs/install.md:43-45](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L43-L45) |
| **5432** | TCP | `postgresql` | TimescaleDB historical data connection port [docs/install.md:43-45](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L43-L45) |
| **3000** | TCP | `grafana-server` | Operational visualization dashboards [docs/install.md:43-45](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L43-L45) |
| **9000** | TCP | `server_realtime_auth` | Core API, GraphQL, and WebSocket server [docs/install.md:43-45](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L43-L45) |
| **8080** | TCP | `metabase` | Business intelligence analytics service [docs/install.md:43-45](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L43-L45) |

Sources: [docs/install.md:43-45](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L43-L45)

### Default Protocol Driver Ports
| Port | Protocol | Driver Service | Role |
| :--- | :--- | :--- | :--- |
| **2404** | TCP | `iec104server` / `iec104client` | IEC 60870-5-104 power system automation [docs/docker_image.md:14-15](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L14-L15) |
| **4840** | TCP | `opcuaserver` / `opcuaclient` | OPC-UA industrial interoperability [docs/docker_image.md:18-19](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L18-L19) |
| **20000** | TCP | `dnp3server` / `dnp3client` | DNP3 telecontrol protocol [docs/docker_image.md:16](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L16) |
| **1883** | TCP | `mqtt-sparkplug` | MQTT Sparkplug B IoT telemetry [docs/docker_image.md:20](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L20) |

Sources: [docs/docker_image.md:14-20](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L14-L20)

---

## Architecture Diagrams: Natural Language to Code Entity Space

The following diagrams map system requirements and deployment components to their exact code entities, source directories, and execution binaries.

### Diagram: Build-Time to Runtime Code Entity Mapping
```mermaid
graph TD
    subgraph "Build_Toolchains"
        B_GO["golang:1.27-alpine"]
        B_NODE["node:22-alpine"]
        B_MAVEN["maven:3-eclipse-temurin-21"]
    end

    subgraph "Source_Code_Modules"
        SC_GO["src/iec60870-5"]
        SC_NODE["src/server_realtime_auth"]
        SC_JAVA["src/plc4j-client"]
    end

    subgraph "Code_Executables_And_Services"
        EX_IEC104["iec104client"]
        EX_AUTH["server_realtime_auth"]
        EX_PLC4J["plc4j-client.jar"]
    end

    B_GO --> SC_GO
    B_NODE --> SC_NODE
    B_MAVEN --> SC_JAVA

    SC_GO --> EX_IEC104
    SC_NODE --> EX_AUTH
    SC_JAVA --> EX_PLC4J
```
Sources: [Dockerfile:53-154](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L53-L154), [compile-docker/docker-compose.yaml:17-69](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L17-L69)

### Diagram: Process Supervisor and Storage Mapping
```mermaid
graph LR
    subgraph "Process_Manager_Space"
        SUP["supervisord"]
    end

    subgraph "Service_Code_Entities"
        S1["server_realtime_auth"]
        S2["cs_data_processor"]
        S3["iec104client"]
        S4["opcua-client"]
    end

    subgraph "Storage_Code_Entities"
        DB1[("mongodb_realtime")]
        DB2[("postgresql_timescaledb")]
    end

    SUP -- "manages" --> S1
    SUP -- "manages" --> S2
    SUP -- "manages" --> S3
    SUP -- "manages" --> S4

    S1 <--> DB1
    S2 <--> DB1
    S2 --> DB2
    S3 <--> DB1
    S4 <--> DB1
```
Sources: [supervisord.conf:11-37](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L11-L37), [compile-docker/docker-compose.yaml:17-43](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L17-L43)

---
