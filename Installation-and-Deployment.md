# Installation and Deployment

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/protocol-driver-development/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md)
- [compile-docker/docker-compose.yaml](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml)
- [docs/install.md](https://github.com/riclolsen/json-scada/blob/master/docs/install.md)
- [platform-linux/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-linux/AGENTS.md)
- [platform-linux/build.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/build.sh)
- [platform-linux/install-lib.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh)
- [platform-rhel/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/AGENTS.md)
- [platform-rhel/inkscape-plus-sage.sh](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/inkscape-plus-sage.sh)
- [platform-rhel/json-scada-install.sh](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh)
- [platform-rhel/nodered_runtime.ini](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/nodered_runtime.ini)
- [platform-rhel/server_realtime_auth.ini](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/server_realtime_auth.ini)
- [platform-windows/build.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/build.bat)
- [platform-windows/buildupd.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/buildupd.bat)

</details>



## Purpose and Scope

This page provides a high-level overview of deployment options and the general installation workflow for JSON-SCADA across different operating systems and container environments [docs/install.md:3-11](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L3-L11). JSON-SCADA supports native Windows environments via an NSIS installer [docs/install.md:35-37](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L35-L37), Linux distributions (such as RHEL 9/10 and Ubuntu 24.04/26.04) via automated shell scripts [platform-rhel/json-scada-install.sh:1-13](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L1-L13), [platform-ubuntu/json-scada-install.sh:1-11](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L1-L11), and containerized execution using Docker Compose [compile-docker/docker-compose.yaml:1-12](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L1-L12).

Sources: [docs/install.md:3-11](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L3-L11), [docs/install.md:35-37](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L35-L37), [platform-rhel/json-scada-install.sh:1-13](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L1-L13), [platform-ubuntu/json-scada-install.sh:1-11](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L1-L11), [compile-docker/docker-compose.yaml:1-12](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L1-L12)

### Deployment Overview and Architecture

The JSON-SCADA deployment architecture integrates core databases (MongoDB and PostgreSQL/TimescaleDB), web infrastructure (Nginx), process supervision (`WinSW` or `supervisord`), and protocol drivers [docs/install.md:35-37](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L35-L37), [platform-rhel/json-scada-install.sh:100-105](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L100-L105), [compile-docker/docker-compose.yaml:17-44](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L17-L44).

Title: Deployment Options to Code/Script Entities
```mermaid
flowchart TD
    A["DeploymentOptions"] --> B["WindowsInstaller: json-scada.nsi"]
    A --> C["LinuxScripts: json-scada-install.sh"]
    A --> D["DockerCompose: docker-compose.yaml"]
    A --> E["ReplicationServices: mongofw / mongowr"]

    B --> F["ServiceManager: WinSW"]
    C --> G["RHEL: platform-rhel/json-scada-install.sh"]
    C --> H["Ubuntu: platform-ubuntu/json-scada-install.sh"]
    D --> I["ContainerRuntime: compile-docker/docker-compose.yaml"]
    E --> J["MongoDBReplication: mongofw / mongowr"]
```

Sources: [docs/install.md:35-37](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L35-L37), [platform-rhel/json-scada-install.sh:1-13](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L1-L13), [platform-ubuntu/json-scada-install.sh:1-11](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L1-L11), [compile-docker/docker-compose.yaml:1-12](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L1-L12), [compile-docker/docker-compose.yaml:84-86](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L84-L86)

### General Installation Workflow

Regardless of the target platform, setting up JSON-SCADA follows a consistent workflow: installing prerequisites (such as Go, .NET, Java, and Node.js), configuring underlying database engines (MongoDB replica sets and TimescaleDB), deploying web frontend and reverse proxy configurations, and setting up process managers to launch protocol drivers and realtime services [platform-rhel/json-scada-install.sh:43-168](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L43-L168), [platform-ubuntu/json-scada-install.sh:110-162](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L110-L162), [docs/install.md:35-46](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L35-L46).

Title: Installation Workflow Sequence
```mermaid
flowchart LR
    subgraph "SetupPhase"
        S1["PrerequisitesCheck"] --> S2["DatabaseInstallation: mongod / postgresql"]
    end
    subgraph "ExecutionPhase"
        S2 --> S3["SchemaSeedInitialization"]
        S3 --> S4["ProcessManagerConfiguration: WinSW / supervisord"]
        S4 --> S5["ServiceStartup: start_services.bat / supervisorctl"]
    end
```

Sources: [platform-rhel/json-scada-install.sh:43-168](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L43-L168), [platform-ubuntu/json-scada-install.sh:110-162](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L110-L162), [docs/install.md:35-46](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L35-L46)

### Windows Installation

For Windows environments, JSON-SCADA offers a comprehensive NSIS installer that bundles MongoDB, PostgreSQL, Grafana, Metabase, Nginx, and runtime components [docs/install.md:35-37](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L35-L37). Service management is handled via `WinSW`, and quickstart execution is managed through desktop shortcuts (`_Start_Services`, `_JSON SCADA WEB`) [docs/install.md:41-64](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L41-L64).

For step-by-step instructions and service management details, see [Windows Installation](/riclolsen/json-scada/wiki/Windows-Installation).

Sources: [docs/install.md:35-64](https://github.com/riclolsen/json-scada/blob/master/docs/install.md#L35-L64)

### Linux Installation

Linux deployments on RHEL 9/10 and Ubuntu 24.04/26.04 are automated using installation scripts located in the platform directories [platform-rhel/json-scada-install.sh:1-13](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L1-L13), [platform-ubuntu/json-scada-install.sh:1-11](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L1-L11). These scripts handle package dependencies, configure systemd services for MongoDB and PostgreSQL/TimescaleDB, set up Nginx, and configure Supervisor (`supervisord.conf`) for process management of protocol drivers [platform-rhel/json-scada-install.sh:100-116](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L100-L116), [platform-ubuntu/json-scada-install.sh:128-147](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L128-L147).

For complete configuration guides, see [Linux Installation](/riclolsen/json-scada/wiki/Linux-Installation).

Sources: [platform-rhel/json-scada-install.sh:1-13](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L1-L13), [platform-rhel/json-scada-install.sh:100-116](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh#L100-L116), [platform-ubuntu/json-scada-install.sh:1-11](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L1-L11), [platform-ubuntu/json-scada-install.sh:128-147](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh#L128-L147)

### Docker Deployment

JSON-SCADA provides build configurations and composition files supporting containerized deployments using Docker or Podman [compile-docker/docker-compose.yaml:1-12](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L1-L12). It packages MongoDB, PostgreSQL/TimescaleDB, Grafana, Metabase, and pre-configured protocol drivers into reproducible runtime images.

For deployment configuration and production considerations, see [Docker Deployment](/riclolsen/json-scada/wiki/Docker-Deployment).

Sources: [compile-docker/docker-compose.yaml:1-12](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L1-L12)

### One-Way Replication Setup

For distributed architectures requiring data mirroring, JSON-SCADA supports one-way replication between instances using specialized `mongofw` and `mongowr` services [compile-docker/docker-compose.yaml:84-86](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L84-L86). This allows secure forwarding of realtime and historical data across network boundaries or hierarchical SCADA tiers.

For configuration details, see [One-Way Replication Setup](/riclolsen/json-scada/wiki/One-Way-Replication-Setup).

Sources: [compile-docker/docker-compose.yaml:84-86](https://github.com/riclolsen/json-scada/blob/master/compile-docker/docker-compose.yaml#L84-L86)

---
