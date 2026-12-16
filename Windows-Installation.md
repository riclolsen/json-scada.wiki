# Windows Installation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/riclolsen/json-scada/blob/master/README.md)
- [index.md](https://github.com/riclolsen/json-scada/blob/master/index.md)
- [platform-windows/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-windows/AGENTS.md)
- [platform-windows/create_services.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/create_services.bat)
- [platform-windows/initial_setup.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat)
- [platform-windows/install_n8n.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/install_n8n.bat)
- [platform-windows/json-scada.nsi](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi)
- [platform-windows/kill_processes_by_pattern.ps1](https://github.com/riclolsen/json-scada/blob/master/platform-windows/kill_processes_by_pattern.ps1)
- [platform-windows/release_notes.txt](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt)
- [platform-windows/remove_services.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/remove_services.bat)
- [platform-windows/restart_protocols.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/restart_protocols.bat)
- [platform-windows/restart_services.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/restart_services.bat)
- [platform-windows/start_protocols.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_protocols.bat)
- [platform-windows/start_services.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat)
- [platform-windows/stop_protocols.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/stop_protocols.bat)
- [platform-windows/stop_services.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/stop_services.bat)
- [src/AdminUI/public/release_notes.txt](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/public/release_notes.txt)
- [src/AdminUI/src/App.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue)

</details>



This page details the step-by-step Windows installation process for JSON-SCADA using the Nullsoft Scriptable Install System (NSIS) installer script (`platform-windows/json-scada.nsi`) [platform-windows/json-scada.nsi:1-30](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L1-L30). It covers environment prerequisites, directory structures, bundled runtime components, background service orchestration via **WinSW** (Windows Service Wrapper), and initial database seeding [platform-windows/create_services.bat:7-28](https://github.com/riclolsen/json-scada/blob/master/platform-windows/create_services.bat#L7-L28).

Sources: [platform-windows/json-scada.nsi:1-30](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L1-L30), [platform-windows/create_services.bat:7-28](https://github.com/riclolsen/json-scada/blob/master/platform-windows/create_services.bat#L7-L28)

## Prerequisites

Before launching the NSIS installer or initialization scripts, verify that the Windows environment meets the following specifications:
*   **Operating System**: Windows 10/11 Pro, Home, Enterprise, or Windows Server 2019+ (64-bit architecture only). The installer script explicitly validates 64-bit execution via `${RunningX64}` checks [platform-windows/json-scada.nsi:46-49](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L46-L49).
*   **Hardware Specifications**: At least 12GB of RAM and 30GB of free disk space on the `C:` drive [platform-windows/release_notes.txt:112-115](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L112-L115).
*   **Administrative Rights**: Administrator privileges are mandatory to register Windows services via WinSW and configure system ports [platform-windows/json-scada.nsi:14](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L14), [platform-windows/create_services.bat:1-5](https://github.com/riclolsen/json-scada/blob/master/platform-windows/create_services.bat#L1-L5).
*   **Network Ports**: The following TCP ports must remain unblocked:
    *   `80 / 443`: Nginx reverse proxy (Web HMI and Admin UI) [platform-windows/json-scada.nsi:189-190](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L189-L190).
    *   `27017`: MongoDB instance [platform-windows/initial_setup.bat:25](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat#L25).
    *   `5432`: PostgreSQL instance [platform-windows/initial_setup.bat:15-17](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat#L15-L17).
    *   `3000`: Grafana server [platform-windows/start_services.bat:29](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L29).
    *   `3001`: Metabase server [platform-windows/start_services.bat:30-31](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L30-L31).

Sources: [platform-windows/json-scada.nsi:14-49](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L14-L49), [platform-windows/release_notes.txt:112-115](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L112-L115), [platform-windows/initial_setup.bat:15-25](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat#L15-L25), [platform-windows/start_services.bat:29-31](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L29-L31)

## Installation Process and Bundled Runtimes

The automated NSIS installer (`platform-windows/json-scada.nsi`) executes a sequential deployment pipeline:
1.  **Mutex & Architecture Check**: Ensures only one installer instance runs concurrently and verifies a 64-bit Windows host [platform-windows/json-scada.nsi:38-49](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L38-L49).
2.  **Upgrade Detection**: Checks for existing installations in `INSTDIR`, detects database versions, and handles pre-install backups via `upgrade.ps1` [platform-windows/json-scada.nsi:51-79](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L51-L79).
3.  **Directory Provisioning**: Deploys all files to `c:\json-scada\` [platform-windows/release_notes.txt:19](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L19).
4.  **Shortcut Generation**: Configures desktop shortcuts for quick access and service startup [platform-windows/release_notes.txt:71-74](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L71-L74).

### Bundled Components
JSON-SCADA includes standalone binaries and runtimes to operate completely offline:
*   **Databases**: MongoDB Community Server and PostgreSQL with TimescaleDB extensions [platform-windows/release_notes.txt:23-25](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L23-L25).
*   **Visualization & Analytics**: Grafana and Metabase [platform-windows/release_notes.txt:26-40](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L26-L40).
*   **Interpreters & Servers**: Nginx, PHP, Node.js, Go runtimes, and Python [platform-windows/release_notes.txt:36-60](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L36-L60).
*   **Engineering Tooling**: Customized Inkscape + SAGE editor environment for SVG synoptic creation [platform-windows/release_notes.txt:33-35](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L33-L35).

Sources: [platform-windows/json-scada.nsi:38-79](https://github.com/riclolsen/json-scada/blob/master/platform-windows/json-scada.nsi#L38-L79), [platform-windows/release_notes.txt:19-60](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L19-L60)

## Service Management with WinSW

JSON-SCADA utilizes **WinSW (Windows Service Wrapper)** (`platform-windows/WinSW.exe`) to wrap standalone executables and scripts as standard Windows background services that run independently of user logon sessions [platform-windows/create_services.bat:7-11](https://github.com/riclolsen/json-scada/blob/master/platform-windows/create_services.bat#L7-L11). Each service is defined by an XML template under `platform-windows\service-templates\JSON_SCADA_<name>.xml` and installed via `platform-windows\winsw-services.ps1` [platform-windows/create_services.bat:8-12](https://github.com/riclolsen/json-scada/blob/master/platform-windows/create_services.bat#L8-L12).

### Core Service Definitions
Services are registered using `platform-windows/create_services.bat` and controlled via batch helper scripts:

| Service Name | Executable / Entry Point | Role & Configuration |
| :--- | :--- | :--- |
| `JSON_SCADA_mongodb` | `mongod.exe` | Runs MongoDB instance [platform-windows/stop_services.bat:33](https://github.com/riclolsen/json-scada/blob/master/platform-windows/stop_services.bat#L33) |
| `JSON_SCADA_postgresql` | `pg_ctl.exe` | Registers PostgreSQL data cluster via `pg_ctl register` [platform-windows/create_services.bat:19-21](https://github.com/riclolsen/json-scada/blob/master/platform-windows/create_services.bat#L19-L21) |
| `JSON_SCADA_server_realtime_auth` | `node.exe index.js` | WebSocket server, GraphQL API, and JWT authentication service [platform-windows/start_services.bat:18](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L18) |
| `JSON_SCADA_cs_data_processor` | `node.exe cs_data_processor.js` | Change stream monitor, value conversion, and alarm flagging [platform-windows/start_services.bat:16](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L16) |
| `JSON_SCADA_calculations` | `calculations.exe` | High-performance formula evaluation engine [platform-windows/start_services.bat:19](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L19) |
| `JSON_SCADA_grafana` | `grafana.exe` | Embedded Grafana instance connected to PostgreSQL `grafanaappdb` [platform-windows/start_services.bat:29](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L29) |

### Service Control Scripts
*   `platform-windows/start_services.bat`: Sequentially starts databases, network checks, data processors, protocol drivers, and web servers [platform-windows/start_services.bat:9-36](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L9-L36).
*   `platform-windows/stop_services.bat`: Gracefully stops web front-ends, protocol drivers, processors, and database servers in reverse dependency order [platform-windows/stop_services.bat:10-37](https://github.com/riclolsen/json-scada/blob/master/platform-windows/stop_services.bat#L10-L37).
*   `platform-windows/remove_services.bat`: Stops all services, terminates lingering processes via `kill_processes_by_pattern.ps1`, and uninstalls WinSW service definitions [platform-windows/remove_services.bat:9-20](https://github.com/riclolsen/json-scada/blob/master/platform-windows/remove_services.bat#L9-L20).

### Service Orchestration Architecture

Title: "Service Orchestration Mapping"
```mermaid
graph TD
    subgraph "Service Controller"
        WinSW["platform-windows/WinSW.exe"]
        WPS["platform-windows/winsw-services.ps1"]
    end

    subgraph "XML Templates"
        XML["platform-windows/service-templates/JSON_SCADA_<name>.xml"]
    end

    subgraph "Windows Services"
        WS_SRA["JSON_SCADA_server_realtime_auth"]
        WS_CSDP["JSON_SCADA_cs_data_processor"]
        WS_CALC["JSON_SCADA_calculations"]
        WS_MONGO["JSON_SCADA_mongodb"]
        WS_PGSQL["JSON_SCADA_postgresql"]
    end

    WPS -- "reads" --> XML
    WinSW -- "wraps" --> WS_SRA
    WinSW -- "wraps" --> WS_CSDP
    WinSW -- "wraps" --> WS_CALC
    WinSW -- "wraps" --> WS_MONGO
    WinSW -- "wraps" --> WS_PGSQL
```
Sources: [platform-windows/create_services.bat:7-28](https://github.com/riclolsen/json-scada/blob/master/platform-windows/create_services.bat#L7-L28), [platform-windows/start_services.bat:9-36](https://github.com/riclolsen/json-scada/blob/master/platform-windows/start_services.bat#L9-L36), [platform-windows/stop_services.bat:10-37](https://github.com/riclolsen/json-scada/blob/master/platform-windows/stop_services.bat#L10-L37), [platform-windows/remove_services.bat:9-20](https://github.com/riclolsen/json-scada/blob/master/platform-windows/remove_services.bat#L9-L20)

## Initial Database Setup and Seeding

Post-installation initialization is handled by automated setup routines in `platform-windows/initial_setup.bat` that prepare both PostgreSQL and MongoDB instances [platform-windows/initial_setup.bat:1-46](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat#L1-L46).

### Execution Sequence
1.  **PostgreSQL Initialization**: Calls `postgresql-initdb.bat`, copies configuration templates (`pg_hba.conf`, `postgresql.conf`), registers the service, and executes SQL creation scripts (`create_tables.sql`, `metabaseappdb.sql`, `grafanaappdb.sql`) [platform-windows/initial_setup.bat:6-18](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat#L6-L18).
2.  **Service Registration**: Invokes `create_services.bat` to provision WinSW services and starts MongoDB [platform-windows/initial_setup.bat:21-23](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat#L21-L23).
3.  **Replica Set & Seeding**: Waits for MongoDB connection availability on port `27017`, initializes replica set config (`a_rs-init.js`), creates databases (`b_create-db.js`), and imports demo datasets (`demo_instances.json`, `demo_connections.json`, `demo_data.json`, `demo_users.json`, etc.) using `mongoimport` [platform-windows/initial_setup.bat:25-46](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat#L25-L46).

### Database Initialization Data Flow

Title: "Database Initialization Flow"
```mermaid
sequenceDiagram
    participant Batch as "platform-windows/initial_setup.bat"
    participant PG as "postgresql-runtime/bin/pg_ctl"
    participant PSQL as "postgresql-runtime/bin/psql"
    participant MG as "mongodb-runtime/bin/mongod"
    participant MIMP as "mongodb-runtime/bin/mongoimport"

    Batch->>PG: "postgresql-initdb.bat & register service"
    Batch->>PSQL: "Execute create_tables.sql, metabaseappdb.sql, grafanaappdb.sql"
    Batch->>MG: "Start mongodb service"
    Batch->>MIMP: "Import demo_instances.json & demo_data.json into realtimeData"
```
Sources: [platform-windows/initial_setup.bat:1-46](https://github.com/riclolsen/json-scada/blob/master/platform-windows/initial_setup.bat#L1-L46)

## Admin UI and Quickstart

The Windows platform bundle includes the Vue.js-based Admin UI (`src/AdminUI/src/App.vue`), providing multilingual support, authentication management, and live configuration tooling [src/AdminUI/src/App.vue:1-173](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L1-L173).

Default system authentication uses `admin` / `jsonscada` [platform-windows/release_notes.txt:73](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L73). Quickstart operations involve executing `_Start_Services` in the desktop folder, opening `_JSON SCADA WEB`, and interacting with the preconfigured IEC 60870-5-104 demo simulation [platform-windows/release_notes.txt:71-78](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L71-L78).

Sources: [src/AdminUI/src/App.vue:1-173](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/App.vue#L1-L173), [platform-windows/release_notes.txt:71-78](https://github.com/riclolsen/json-scada/blob/master/platform-windows/release_notes.txt#L71-L78)

---
