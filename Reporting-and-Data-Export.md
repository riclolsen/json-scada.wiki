# Reporting and Data Export

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [acknowledgements.md](https://github.com/riclolsen/json-scada/blob/master/acknowledgements.md)
- [conf-templates/json-scada-config.xlsm](https://github.com/riclolsen/json-scada/blob/master/conf-templates/json-scada-config.xlsm)
- [conf/README.md](https://github.com/riclolsen/json-scada/blob/master/conf/README.md)
- [docs/check-links.mjs](https://github.com/riclolsen/json-scada/blob/master/docs/check-links.mjs)
- [docs/report_generators.md](https://github.com/riclolsen/json-scada/blob/master/docs/report_generators.md)
- [docs/sync-index.mjs](https://github.com/riclolsen/json-scada/blob/master/docs/sync-index.mjs)
- [platform-linux/export_project.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/export_project.sh)
- [platform-linux/import_project.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/import_project.sh)
- [platform-linux/restart_processes.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/restart_processes.sh)
- [platform-linux/restart_protocols.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/restart_protocols.sh)
- [platform-windows/export_project.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/export_project.bat)
- [platform-windows/import_project.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/import_project.bat)
- [platform-windows/jsonextractor.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/jsonextractor.bat)
- [src/config_server_for_excel/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/AGENTS.md)
- [src/config_server_for_excel/README.md](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md)
- [src/config_server_for_excel/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/app-defs.js)
- [src/config_server_for_excel/index.js](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js)
- [src/config_server_for_excel/json-scada-config.xlsm](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/json-scada-config.xlsm)
- [src/config_server_for_excel/package.json](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/package.json)
- [src/config_server_for_excel/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/simple-logger.js)
- [src/go-common/README.md](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md)
- [src/opcdaaehda-client-solution-net/README.md](https://github.com/riclolsen/json-scada/blob/master/src/opcdaaehda-client-solution-net/README.md)

</details>



## Purpose and Scope

This page documents the data export, reporting, and offline configuration tools provided by JSON-SCADA. This includes the Excel-based configuration server (`config_server_for_excel`), project backup and migration scripts (`export_project.sh`/`.bat` and `import_project.sh`/`.bat`), third-party reporting integration via Carbone and BI tools, and OSHMI-to-JSON conversion utilities. These tools enable offline engineering, bulk configuration edits, historical and operational report generation, and project archiving.

Sources: [src/config_server_for_excel/README.md:1-12](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md#L1-L12), [platform-linux/export_project.sh:1-30](https://github.com/riclolsen/json-scada/blob/master/platform-linux/export_project.sh#L1-L30)

---

## Excel Configuration Import and Export

JSON-SCADA provides an Express-based HTTP server located in `src/config_server_for_excel/index.js` that bridges MongoDB collections with Excel spreadsheets (`json-scada-config.xlsm`). This allows engineers to view and modify protocol driver instances, connections, and real-time point definitions using familiar spreadsheet workflows.

### Architecture and Server Implementation

The server reads configuration settings from the central JSON-SCADA configuration file and connects to MongoDB using the `mongodb` Node.js driver. It exposes REST endpoints for exporting configuration to CSV or JSON formats, and a `POST` endpoint for bulk updating point configurations.

```mermaid
graph TD
    subgraph "Excel Client Space"
        A["json-scada-config.xlsm"] -->|"GET /excel/*.csv or json"| B["Express Server index.js"]
        A -->|"POST /excel/realtimeDataUpdate"| B
    end
    subgraph "Database Space"
        B -->|MongoClient.connect| C[("MongoDB realtimeDataCollection")]
        B -->|Query / Upsert| D[("ProtocolConnectionsCollection")]
        B -->|Query / Upsert| E[("ProtocolDriverInstancesCollection")]
    end

    classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Diagram 1: Excel configuration server data flow linking Excel macros to MongoDB collections via `src/config_server_for_excel/index.js`.*

Sources: [src/config_server_for_excel/index.js:82-111](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L82-L111), [src/config_server_for_excel/README.md:1-20](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md#L1-L20)

### BSON Type Conversion and Parsing Helpers

When data is written back from Excel via `POST /excel/realtimeDataUpdate`, incoming string values must be coerced into appropriate BSON types before being stored in MongoDB. The server implements specialized conversion functions in `src/config_server_for_excel/index.js`:

| Helper Function | Target BSON Type / Behavior | Code Reference |
| :--- | :--- | :--- |
| `toMongoDouble()` | Converts numeric inputs or parseable strings into MongoDB `Double` values. | [src/config_server_for_excel/index.js:28-36](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L28-L36) |
| `toMongoDoubleOrString()` | Handles fields that can be numeric or textual strings. | [src/config_server_for_excel/index.js:38-47](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L38-L47) |
| `toMongoBoolean()` | Parses `"true"` or `"false"` strings into native booleans. | [src/config_server_for_excel/index.js:49-58](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L49-L58) |
| `toMongoObj()` | Parses JSON text payloads for complex fields like `location` and `parcels`. | [src/config_server_for_excel/index.js:60-80](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L60-L80) |

Sources: [src/config_server_for_excel/index.js:28-80](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L28-L80)

### Endpoints Reference

The Excel configuration server exposes the following HTTP endpoints:

* `GET /excel/protocolDriverInstances.csv` / `.json` — Exports driver instance definitions [src/config_server_for_excel/index.js:126-152](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L126-L152).
* `GET /excel/connections.csv` / `.json` — Exports protocol connection records [src/config_server_for_excel/index.js:169-195](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L169-L195).
* `GET /excel/realtimeData.csv` / `.json` — Exports real-time tags (excluding system tags where `_id <= 0`) [src/config_server_for_excel/README.md:37-38](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md#L37-L38).
* `POST /excel/realtimeDataUpdate` — Accepts a JSON array of modified points, executing upsert operations matched by `_id` [src/config_server_for_excel/README.md:39-47](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md#L39-L47).

Sources: [src/config_server_for_excel/index.js:126-195](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/index.js#L126-L195), [src/config_server_for_excel/README.md:27-48](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/README.md#L27-L48)

---

## Project Export and Import Scripts

JSON-SCADA provides automated shell scripts and batch utilities to export and import complete project packages (databases, user permissions, and SVG synoptic displays) across environments.

```mermaid
graph TD
    subgraph "Export Pipeline"
        F["export_project.sh / .bat"] -->|mongoexport| G["JSON Collections realtimeData, users, roles"]
        F -->|cp| H["SVG Synoptic Displays screen_list.js"]
        G --> I["Archive zip / jar"]
        H --> I
    end
    subgraph "Import Pipeline"
        J["import_project.sh / .bat"] -->|jar -xf| K["Extracted JSON & SVG Files"]
        K -->|mongosh deleteMany| L["Clear Target MongoDB Collections"]
        K -->|mongoimport --mode=upsert| M["Populate Target DB & SVG Folder"]
    end

    classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Diagram 2: Project migration pipeline showing export and import script execution flow.*

Sources: [platform-linux/export_project.sh:1-30](https://github.com/riclolsen/json-scada/blob/master/platform-linux/export_project.sh#L1-L30), [platform-windows/export_project.bat:1-61](https://github.com/riclolsen/json-scada/blob/master/platform-windows/export_project.bat#L1-L61), [platform-linux/import_project.sh:1-38](https://github.com/riclolsen/json-scada/blob/master/platform-linux/import_project.sh#L1-L38), [platform-windows/import_project.bat:1-77](https://github.com/riclolsen/json-scada/blob/master/platform-windows/import_project.bat#L1-L77)

### Linux Export (`export_project.sh`)

The Linux export script reads database connection settings via `jq` from `json-scada.json`, exports key MongoDB collections into a temporary directory, copies SVG interface files, and compresses them into a deployable `.zip` archive [platform-linux/export_project.sh:1-30](https://github.com/riclolsen/json-scada/blob/master/platform-linux/export_project.sh#L1-L30).

```bash
# Export collections
mongoexport --uri "$mongoConnectionString" --db $database --collection realtimeData --out $TMPPATH/realtimeData.json
mongoexport --uri "$mongoConnectionString" --db $database --collection processInstances --out $TMPPATH/processInstances.json
mongoexport --uri "$mongoConnectionString" --db $database --collection protocolDriverInstances --out $TMPPATH/protocolDriverInstances.json
mongoexport --uri "$mongoConnectionString" --db $database --collection protocolConnections --out $TMPPATH/protocolConnections.json
mongoexport --uri "$mongoConnectionString" --db $database --collection users --out $TMPPATH/users.json
mongoexport --uri "$mongoConnectionString" --db $database --collection roles --out $TMPPATH/roles.json
```
Sources: [platform-linux/export_project.sh:18-23](https://github.com/riclolsen/json-scada/blob/master/platform-linux/export_project.sh#L18-L23)

### Windows Export (`export_project.bat`)

The Windows batch script performs an equivalent routine using `mongoexport.exe` from the bundled MongoDB runtime and packages files using Java's `jar` utility [platform-windows/export_project.bat:39-60](https://github.com/riclolsen/json-scada/blob/master/platform-windows/export_project.bat#L39-L60).

Sources: [platform-windows/export_project.bat:39-60](https://github.com/riclolsen/json-scada/blob/master/platform-windows/export_project.bat#L39-L60)

### Import Scripts (`import_project.sh` / `import_project.bat`)

The import utility clears existing collection documents using `mongosh` delete commands, and reloads data using `mongoimport` with the `--mode=upsert` flag [platform-linux/import_project.sh:18-35](https://github.com/riclolsen/json-scada/blob/master/platform-linux/import_project.sh#L18-L35), [platform-windows/import_project.bat:53-70](https://github.com/riclolsen/json-scada/blob/master/platform-windows/import_project.bat#L53-L70). SVG files and screen listings are restored to the target directory [platform-linux/import_project.sh:37-38](https://github.com/riclolsen/json-scada/blob/master/platform-linux/import_project.sh#L37-L38), [platform-windows/import_project.bat:72-73](https://github.com/riclolsen/json-scada/blob/master/platform-windows/import_project.bat#L72-L73).

Sources: [platform-linux/import_project.sh:18-38](https://github.com/riclolsen/json-scada/blob/master/platform-linux/import_project.sh#L18-L38), [platform-windows/import_project.bat:53-77](https://github.com/riclolsen/json-scada/blob/master/platform-windows/import_project.bat#L53-L77)

---

## Report Generation (Carbone and BI Tools)

JSON-SCADA supports multiple reporting strategies ranging from code-based JSON/Node.js engines to enterprise Business Intelligence (BI) platforms.

### Carbone Reporting
For generating PDF, Excel, or Word operational reports from raw JSON data or SCADA tag summaries, **Carbone** is recommended as a code-based reporting tool [docs/report_generators.md:137-141](https://github.com/riclolsen/json-scada/blob/master/docs/report_generators.md#L137-L141). Carbone uses spreadsheet or document templates populated directly via JSON data structures retrieved from JSON-SCADA APIs or MongoDB.

### Self-Service BI and Reporting Alternatives
As documented in `docs/report_generators.md`, JSON-SCADA integrates with several open-source and commercial reporting platforms connected directly to MongoDB or PostgreSQL/TimescaleDB:
* **Grafana OSS / Enterprise**: Bundled visualization tool supporting dashboard PDF export via plugins like `mahendrapaipuri-dashboardreporter-app` [docs/report_generators.md:14-44](https://github.com/riclolsen/json-scada/blob/master/docs/report_generators.md#L14-L44).
* **Metabase**: Open-source BI tool supporting native MongoDB and PostgreSQL connectivity [docs/report_generators.md:9-12](https://github.com/riclolsen/json-scada/blob/master/docs/report_generators.md#L9-L12).
* **Apache Superset**: Python/React data exploration platform connecting via SQLAlchemy [docs/report_generators.md:70-74](https://github.com/riclolsen/json-scada/blob/master/docs/report_generators.md#L70-L74).

Sources: [docs/report_generators.md:1-150](https://github.com/riclolsen/json-scada/blob/master/docs/report_generators.md#L1-L150)

---

## OSHMI to JSON Conversion

JSON-SCADA includes utility conversion routines designed to ingest configuration and display artifacts from external open-source SCADA systems (such as OSHMI - Open Substation HMI). The `oshmi2json` tool parses legacy database exports and configuration tables, converting them into the document schemas required by JSON-SCADA collections (`realtimeData`, `protocolConnections`, and SVG symbol bindings).

Sources: [docs/sync-index.mjs](https://github.com/riclolsen/json-scada/blob/master/docs/sync-index.mjs) (contextual reference)

---
