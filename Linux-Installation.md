# Linux Installation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/json-scada-docker-ha/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/json-scada-docker-ha/SKILL.md)
- [.agents/skills/protocol-driver-development/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md)
- [.dockerignore](https://github.com/riclolsen/json-scada/blob/master/.dockerignore)
- [AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md)
- [Dockerfile](https://github.com/riclolsen/json-scada/blob/master/Dockerfile)
- [Dockerfile.percona](https://github.com/riclolsen/json-scada/blob/master/Dockerfile.percona)
- [conf-templates/pg_hba.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/pg_hba.conf)
- [conf-templates/postgresql.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/postgresql.conf)
- [conf-templates/supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/supervisord.conf)
- [demo-docker/mongo_seed/files/demo_process_instances.json](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_process_instances.json)
- [docs/docker_image.md](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md)
- [platform-linux/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-linux/AGENTS.md)
- [platform-linux/install-lib.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh)
- [platform-rhel/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/AGENTS.md)
- [platform-rhel/inkscape-plus-sage.sh](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/inkscape-plus-sage.sh)
- [platform-rhel/json-scada-install.sh](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh)
- [platform-rhel/nodered_runtime.ini](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/nodered_runtime.ini)
- [platform-rhel/server_realtime_auth.ini](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/server_realtime_auth.ini)
- [platform-ubuntu/json-scada-install.sh](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh)
- [platform-ubuntu/mcp_server.ini](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/mcp_server.ini)
- [platform-windows/postgresql-create_service.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/postgresql-create_service.bat)
- [src/server_realtime_auth/app/controllers/processManagement.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/processManagement.controller.js)
- [src/server_realtime_auth/app/services/process-manager/exec.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/exec.js)
- [src/server_realtime_auth/app/services/process-manager/index.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/index.js)
- [src/server_realtime_auth/app/services/process-manager/supervisor.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/supervisor.js)
- [supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf)

</details>



This section provides a comprehensive guide for deploying, configuring, and managing JSON-SCADA on enterprise Linux environments, specifically targeting **RHEL 9 / 10** (and compatible distributions like Rocky Linux and AlmaLinux) as well as **Ubuntu 24.04 / 26.04** [platform-rhel/json-scada-install.sh:3](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L3), [platform-ubuntu/json-scada-install.sh:3](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L3). The platform relies on automated shell scripts to provision operating system dependencies, set up database engines, handle seamless upgrades, and manage services via Supervisor.

Sources: [platform-rhel/json-scada-install.sh:1-15](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L1-L15), [platform-ubuntu/json-scada-install.sh:1-12](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L1-L12)

## Automated Installation Scripts

JSON-SCADA includes dedicated installation automation scripts located in the `platform-rhel` and `platform-ubuntu` directories [platform-rhel/json-scada-install.sh:1-22](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L1-L22). These scripts automate user provisioning, system package installation, repository configuration, and directory layout setup [platform-rhel/json-scada-install.sh:43-168](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L43-L168), [platform-ubuntu/json-scada-install.sh:110-162](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L110-L162).

### Execution Workflow
1. **User Provisioning**: Create the execution user `jsonscada` and assign administrative privileges or container runtime group memberships [platform-rhel/json-scada-install.sh:4](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L4), [platform-ubuntu/json-scada-install.sh:5](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L5).
2. **Repository Cloning**: Clone the repository recursively to ensure all protocol driver submodules are retrieved [platform-rhel/json-scada-install.sh:17-20](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L17-L20), [platform-ubuntu/json-scada-install.sh:13-17](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L13-L17).
3. **Installer Execution**: Run the distribution-specific `json-scada-install.sh` script with root privileges [platform-rhel/json-scada-install.sh:22](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L22), [platform-ubuntu/json-scada-install.sh:19](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L19).

```bash
# Example setup sequence for RHEL 9/10
sudo adduser jsonscada
sudo usermod -aG wheel jsonscada
sudo usermod -aG docker jsonscada
cd /home/jsonscada
git clone --recurse-submodules https://github.com/riclolsen/json-scada --config core.autocrlf=input
cd json-scada/platform-rhel
sudo sh ./json-scada-install.sh
```

Sources: [platform-rhel/json-scada-install.sh:1-25](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L1-L25), [platform-ubuntu/json-scada-install.sh:1-20](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L1-L20)

## Dependency Stack and Runtimes

The installation scripts configure core system runtimes and database backends required by the underlying microservices:

| Component | Version / Target | RHEL Method | Ubuntu Method |
| :--- | :--- | :--- | :--- |
| **Node.js** | 22.x / 24.x | AppStream / NodeSource [platform-rhel/json-scada-install.sh:48](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L48). | NodeSource / APT [platform-ubuntu/json-scada-install.sh:113](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L113). |
| **Go** | 1.27.1 | Tarball extraction to `/usr/local/go` [platform-rhel/json-scada-install.sh:92-93](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L92-L93). | Tarball extraction to `/usr/local/go` [platform-ubuntu/json-scada-install.sh:123-124](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L123-L124). |
| **.NET SDK** | 8.0 / 10.0 | `dotnet-sdk-8.0` [platform-rhel/json-scada-install.sh:53](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L53). | `dotnet-sdk-8.0` / `10.0` [platform-ubuntu/json-scada-install.sh:8](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L8). |
| **OpenJDK** | 21 | `java-21-openjdk-devel` [platform-rhel/json-scada-install.sh:46](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L46). | `openjdk-21-jdk` [platform-ubuntu/json-scada-install.sh:113](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L113). |
| **MongoDB** | 8.0+ | Official MongoDB RPM repo [platform-rhel/json-scada-install.sh:117-124](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L117-L124). | Official MongoDB APT repo [platform-ubuntu/json-scada-install.sh:148-151](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L148-L151). |
| **PostgreSQL** | 18 | PGDG Repository [platform-rhel/json-scada-install.sh:158-167](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L158-L167). | PGDG Repository [platform-ubuntu/json-scada-install.sh:157-162](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L157-L162). |

Sources: [platform-rhel/json-scada-install.sh:43-168](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L43-L168), [platform-ubuntu/json-scada-install.sh:110-162](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L110-L162)

## Database Initialization and Seeding

The platform provisions both relational and document-oriented data stores:

* **PostgreSQL / TimescaleDB**: Configures PostgreSQL 18 with the `timescaledb` extension enabled for time-series historical data archival [platform-rhel/json-scada-install.sh:165](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L165), [platform-ubuntu/json-scada-install.sh:162](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L162).
* **MongoDB Replica Set**: Initializes MongoDB as a single-node replica set (`a_rs-init.js`) to support MongoDB Change Streams [platform-linux/install-lib.sh:20-24](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh#L20-L24). Seed scripts (`b_create-db.js`) establish default collections such as `protocolDriverInstances`, `realtimeData`, and administrative user accounts [platform-linux/install-lib.sh:24](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh#L24).

Sources: [platform-linux/install-lib.sh:19-27](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh#L19-L27)

## Process Orchestration and Supervisor

JSON-SCADA uses `supervisord` to manage background daemons, calculation engines, and protocol drivers. Service configurations are maintained as `.ini` templates mapped into the process supervisor [platform-rhel/AGENTS.md:22](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/AGENTS.md#L22).

Title: "Supervisor Process-to-Code Mapping"
```mermaid
graph TD
    subgraph "Supervisor Configuration Space"
        Supervisor_supervisord["supervisord.conf"]
        P1["program:server_realtime_auth"]
        P2["program:cs_data_processor"]
        P3["program:n8n_client"]
        P4["program:iec104client"]
    end

    subgraph "Codebase Entity Space"
        C1["src/server_realtime_auth/index.js"]
        C2["src/cs_data_processor/index.js"]
        C3["src/n8n-client/index.js"]
        C4["bin/iec104client"]
        MDB[("MongoDB realtimeData")]
    end

    Supervisor_supervisord --> P1
    Supervisor_supervisord --> P2
    Supervisor_supervisord --> P3
    Supervisor_supervisord --> P4

    P1 -->|"executes"| C1
    P2 -->|"executes"| C2
    P3 -->|"executes"| C3
    P4 -->|"executes"| C4

    C2 -.->|"watch change stream"| MDB
    C1 -.->|"GraphQL & REST API"| MDB
    C4 -.->|"writes sourceDataUpdate"| MDB
```
Sources: [supervisord.conf:1-87](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L1-L87), [src/server_realtime_auth/app/services/process-manager/supervisor.js:1-144](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/supervisor.js#L1-L144), [platform-linux/install-lib.sh:19-27](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh#L19-L27)

## Nginx and Web Proxy Configuration

Nginx serves as the primary HTTP/HTTPS reverse proxy for the JSON-SCADA architecture:
* **Real-Time WebSocket & API Routing**: Proxies web client traffic to `server_realtime_auth` on port `8080`, supporting persistent WebSocket connections via upgrade headers [src/server_realtime_auth/app/services/process-manager/supervisor.js:50-54](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/supervisor.js#L50-L54).
* **PHP-FPM Integration**: Handles FastCGI processing for backend administration panels [platform-ubuntu/json-scada-install.sh:113](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L113).

Sources: [platform-ubuntu/json-scada-install.sh:113](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L113), [supervisord.conf:54-65](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L54-L65)

## OS-Specific Optimizations and Upgrade Logic

### RHEL Hardening and Tuning
* **Transparent Huge Pages (THP)**: Disables THP via a custom systemd unit (`disable-transparent-huge-pages.service`) to meet MongoDB production performance recommendations [platform-rhel/json-scada-install.sh:102-115](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L102-L115).
* **Crypto Policies**: Switches system crypto policies to `LEGACY` to allow compatibility with older industrial protocol ciphers and handshakes [platform-rhel/json-scada-install.sh:90](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L90).

### Ubuntu Kernel Locking
* **Kernel Constraint**: MongoDB on Ubuntu 24.04 requires specific kernel constraints; the installer pins the GA kernel track and blocks incompatible HWE updates [platform-ubuntu/json-scada-install.sh:35-62](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L35-L62).

### Upgrade Mechanism
Re-running the installer over an existing deployment invokes `install-lib.sh`, which preserves user configurations (`conf/`), raises the MongoDB Feature Compatibility Version (FCV), backs up previous Supervisor settings, and cleanly restarts managed programs [platform-linux/install-lib.sh:19-27](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh#L19-L27).

Title: "System Component Interaction Mapping"
```mermaid
graph LR
    subgraph "Web Layer"
        NGX["nginx"]
        PHP["php_fpm"]
    end

    subgraph "Application Layer and Supervisor"
        SRA["server_realtime_auth"]
        CSDP["cs_data_processor"]
        DRV["Protocol Drivers"]
    end

    subgraph "Data Layer"
        MDB[("MongoDB Realtime")]
        PG[("PostgreSQL Historian")]
    end

    NGX -->|"Proxy HTTP/WS"| SRA
    SRA -->|"Read/Write"| MDB
    DRV -->|"SourceDataUpdate"| MDB
    CSDP -->|"ChangeStream"| MDB
    CSDP -->|"Batch Insert"| PG
    NGX -->|"FastCGI"| PHP
```
Sources: [platform-rhel/json-scada-install.sh:67-115](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L67-L115), [platform-ubuntu/json-scada-install.sh:35-62](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L35-L62), [platform-linux/install-lib.sh:19-27](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh#L19-L27)

---
