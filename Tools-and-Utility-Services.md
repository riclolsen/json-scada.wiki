# Tools and Utility Services

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [conf-templates/json-scada-config.xlsm](https://github.com/riclolsen/json-scada/blob/master/conf-templates/json-scada-config.xlsm)
- [src/config_server_for_excel/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/AGENTS.md)
- [src/config_server_for_excel/README.md](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md)
- [src/config_server_for_excel/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/app-defs.js)
- [src/config_server_for_excel/index.js](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js)
- [src/config_server_for_excel/json-scada-config.xlsm](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/json-scada-config.xlsm)
- [src/config_server_for_excel/package.json](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/package.json)
- [src/config_server_for_excel/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/simple-logger.js)
- [src/jscli/.gitignore](https://github.com/riclolsen/json-scada/blob/master/src/jscli/.gitignore)
- [src/jscli/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/jscli/AGENTS.md)
- [src/jscli/README.md](https://github.com/riclolsen/json-scada/blob/master/src/jscli/README.md)
- [src/jscli/jscli/__init__.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/__init__.py)
- [src/jscli/jscli/cli.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/cli.py)
- [src/jscli/jscli/formats.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/formats.py)
- [src/jscli/jscli/http.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/http.py)
- [src/jscli/jscli/shortcuts.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/shortcuts.py)
- [src/oshmi_sync/README.md](https://github.com/riclolsen/json-scada/blob/master/src/oshmi_sync/README.md)
- [src/oshmi_sync/composer.json](https://github.com/riclolsen/json-scada/blob/master/src/oshmi_sync/composer.json)
- [src/oshmi_sync/composer.lock](https://github.com/riclolsen/json-scada/blob/master/src/oshmi_sync/composer.lock)
- [src/oshmi_sync/oshmi_sync.php](https://github.com/riclolsen/json-scada/blob/master/src/oshmi_sync/oshmi_sync.php)

</details>



The purpose of this section is to provide a high-level overview of the auxiliary tools, configuration utilities, migration scripts, and administrative services included in the JSON-SCADA platform. These components streamline engineering tasks, configuration management via spreadsheets, historical reporting, command-line operations, and system maintenance.

As this is a parent page, it summarizes the key utility domains. For deep technical implementation details, see the child pages:
- [Reporting and Data Export](/riclolsen/json-scada/wiki/Reporting-and-Data-Export)
- [Backup, CLI and Simulation Utilities](/riclolsen/json-scada/wiki/Backup-CLI-and-Simulation-Utilities)

---

## Tooling and Service Ecosystem Overview

JSON-SCADA provides various out-of-band tools that interface directly with MongoDB collections, HTTP REST endpoints, or GraphQL APIs to support operators and system integrators.

```mermaid
graph TD
    subgraph "Engineering Tools"
        ExcelServer["Excel Config Server\nsrc/config_server_for_excel/index.js"]
        OshmiRsync["OSHMI Sync Utility\nsrc/oshmi_sync/oshmi_sync.php"]
    end

    subgraph "CLI & Automation"
        JSCLI["Python CLI Client\nsrc/jscli/jscli/shortcuts.py"]
    end

    subgraph "SCADA Core"
        MongoDB[(MongoDB Database)]
        GraphQLAPI["GraphQL/HTTP API\nserver_realtime_auth"]
    end

    ExcelServer -->|Reads/Writes Collections| MongoDB
    OshmiRsync -->|Syncs Notes/Limits| MongoDB
    JSCLI -->|Executes Mutations/Queries| GraphQLAPI
```
*Diagram: Overview of tool integrations with JSON-SCADA data layers.*

Sources: [src/config_server_for_excel/index.js:82-106](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L82-L106), [src/oshmi_sync/oshmi_sync.php:20-27](https://github.com/riclolsen/json-scada/blob/master/src/oshmi_sync/oshmi_sync.php#L20-L27), [src/jscli/jscli/shortcuts.py:42-60](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/shortcuts.py#L42-L60)

---

## 17.1 Reporting and Data Export

The reporting and configuration export ecosystem handles bulk point configuration via spreadsheets, automated report generation, database migrations, and project backup/restore workflows.

The **Config Server for Excel** (`src/config_server_for_excel/index.js`) serves as an intermediary HTTP backend for the `json-scada-config.xlsm` workbook (`conf-templates/json-scada-config.xlsm`). It exposes CSV and JSON endpoints for protocol driver instances, connections, and real-time tags, while accepting batched updates back into MongoDB [src/config_server_for_excel/README.md:3-48](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md#L3-L48).

Additionally, data migration scripts such as `oshmi_sync.php` bridge legacy OSHMI SQLite databases (`notes.sl3`, `dumpdb.sl3`) directly into JSON-SCADA's `realtimeData` collection [src/oshmi_sync/oshmi_sync.php:41-109](https://github.com/riclolsen/json-scada/blob/master/src/oshmi_sync/oshmi_sync.php#L41-L109).

For detailed instructions on configuring spreadsheets, Carbone report generators, and project migration tooling, see [Reporting and Data Export](/riclolsen/json-scada/wiki/Reporting-and-Data-Export).

Sources: [src/config_server_for_excel/index.js:126-196](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L126-L196), [src/config_server_for_excel/README.md:1-59](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md#L1-L59), [src/oshmi_sync/oshmi_sync.php:1-125](https://github.com/riclolsen/json-scada/blob/master/src/oshmi_sync/oshmi_sync.php#L1-L125)

---

## 17.2 Backup, CLI and Simulation Utilities

Operational maintenance, scripted automation, and interactive administrative tasks are handled by a suite of command-line tools and helper services.

- **`jscli`**: A robust Python command-line client (`src/jscli/jscli/shortcuts.py`) that connects to JSON-SCADA servers over HTTPS/GraphQL. It supports tag queries, history exports, command execution, alarm/event acknowledgments, and bulk property imports using JSON, CSV, XLSX, or ODS formats [src/jscli/README.md:1-70](https://github.com/riclolsen/json-scada/blob/master/src/jscli/README.md#L1-L70).
- **Database Utilities**: Backup and restore scripts (`backup-mongo`) handle point-in-time snapshots and collection migrations.
- **User and Simulation Management**: Administrative scripts like `updateUser` manage credentials and RBAC roles, while simulation helpers (`demo_simul`) generate test telemetry and alerts.

For a complete reference on CLI options, backup automation, and event-alert bridging, see [Backup, CLI and Simulation Utilities](/riclolsen/json-scada/wiki/Backup-CLI-and-Simulation-Utilities).

Sources: [src/jscli/jscli/shortcuts.py:100-149](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/shortcuts.py#L100-L149), [src/jscli/README.md:1-130](https://github.com/riclolsen/json-scada/blob/master/src/jscli/README.md#L1-L130)

---
