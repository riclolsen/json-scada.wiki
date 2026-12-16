# MCP Tool Reference

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/iec61131-programming/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/iec61131-programming/SKILL.md)
- [src/mcp-json-scada-db/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md)
- [src/mcp-json-scada-db/README.md](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md)
- [src/mcp-json-scada-db/package-lock.json](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/package-lock.json)
- [src/mcp-json-scada-db/package.json](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/package.json)
- [src/mcp-json-scada-db/src/jsonscada/config.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/config.ts)
- [src/mcp-json-scada-db/src/jsonscada/drivers.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/drivers.ts)
- [src/mcp-json-scada-db/src/jsonscada/service-settings.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/service-settings.ts)
- [src/mcp-json-scada-db/src/mcp-server.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts)
- [src/mcp-json-scada-db/src/skill-catalog.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/skill-catalog.ts)
- [src/mcp-json-scada-db/src/tools/collections.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/collections.ts)
- [src/mcp-json-scada-db/src/tools/commands.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/commands.ts)
- [src/mcp-json-scada-db/src/tools/displays.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/displays.ts)
- [src/mcp-json-scada-db/src/tools/history.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/history.ts)
- [src/mcp-json-scada-db/src/tools/iec61131.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/iec61131.ts)
- [src/mcp-json-scada-db/src/tools/inspect.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/inspect.ts)
- [src/mcp-json-scada-db/src/tools/points.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/points.ts)
- [src/mcp-json-scada-db/src/tools/project.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/project.ts)
- [src/mcp-json-scada-db/src/tools/skills.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/skills.ts)
- [src/mcp-json-scada-db/src/tools/status.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/status.ts)
- [src/mcp-json-scada-db/src/tools/util.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/util.ts)
- [src/server_realtime_auth/app/controllers/iec61131.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/iec61131.controller.js)

</details>



## Purpose and Scope

This page provides a comprehensive technical catalog of the Model Context Protocol (MCP) server modules implemented in `{json:scada}` (`mcp-json-scada-db`). The MCP server enables AI models and external agents to securely inspect database collections, query realtime and historical points, dispatch control commands, manage project lifecycle elements, and interact with IEC 61131 soft-PLC runtimes.

The server supports both `stdio` and HTTP (stateless) transports, integrating directly with MongoDB via `ConnectionManager` for read-only telemetry and delegating administrative and write operations to the `server_realtime_auth` AdminUI API via `AdminApiClient`.

Sources: [src/mcp-json-scada-db/README.md:1-66](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L1-L66), [src/mcp-json-scada-db/AGENTS.md:1-37](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L1-L37), [src/mcp-json-scada-db/src/mcp-server.ts:73-128](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts#L73-L128)

---

## 1. MCP Tool Architecture & Data Flow

The MCP server architecture splits requests into two primary execution paths depending on mutability and privilege requirements:
1. **Direct MongoDB Read Path**: Handled by read-optimized tool modules using `ConnectionManager` to query collections (`realtimeData`, `hist`, `soeData`, etc.) directly.
2. **Admin/Operator Write Path**: Handled by administrative and control modules that authenticate against the `server_realtime_auth` REST/Invoke API via `AdminApiClient`.

```mermaid
graph TD
    subgraph "Natural Language Space"
        AI["AI Assistant / Client"]
    end

    subgraph "Code Entity Space"
        Server["buildServer() in src/mcp-server.ts"]
        CM["ConnectionManager in connection-manager.ts"]
        AA["AdminApiClient in admin-api.ts"]

        subgraph "Read Path"
            PT["search_points / get_point in points.ts"]
            QT["query_collection in collections.ts"]
        end

        subgraph "Write / Control Path"
            CT["send_command in commands.ts"]
            IT["iec61131_deploy in iec61131.ts"]
        end

        DB[(MongoDB Database)]
        API["server_realtime_auth Backend API"]
    end

    AI -->|"MCP Request (stdio / HTTP)"| Server
    Server --> PT
    Server --> QT
    Server --> CT
    Server --> IT

    PT -->|"Direct Query"| CM
    QT -->|"Direct Query"| CM
    CM --> DB

    CT -->|"Queue Command / Write"| CM
    IT -->|"HTTP Invoke"| AA
    AA --> API
```

---

## 2. Collections and Inspection Module

The collections and inspection modules provide database exploration utilities, schema mapping, and arbitrary read-only queries with safety constraints against confidential credential fields.

* **`list_collections`**: Enumerates all database collection names.
  * Inputs: None.
  * Outputs: JSON array of string collection names.
* **`query_collection`**: Runs filtered, projected, and sorted read-only queries using MongoDB Extended JSON.
  * Inputs: `collection` (string), `query` (optional EJSON string), `projection` (optional EJSON string), `sort` (optional EJSON string), `limit` (integer, 1–100, default 5), `offset` (integer, default 0).
  * Outputs: Array of matching documents (redacted for sensitive fields).
* **`describe_collection`**: Returns estimated document count and up to three sample documents.
  * Inputs: `collection` (string).
  * Outputs: Text summary with estimated count and sample JSON structure.
* **`get_database_schema`**: Returns documented schemas for core collections (`realtimeData`, `hist`, `soeData`, `secEvents`, etc.).
  * Inputs: None.
  * Outputs: Text description of key fields and types.

```mermaid
graph TD
    subgraph "Natural_Language_Space"
        NL["Explore Database Schema and Query Collections"]
    end

    subgraph "Code_Entity_Space"
        LC["list_collections() in collections.ts"]
        QC["query_collection() in collections.ts"]
        DC["describe_collection() in inspect.ts"]
        GDS["get_database_schema() in inspect.ts"]

        CM["ConnectionManager"]
        DB[(MongoDB)]
    end

    NL --> LC
    NL --> QC
    NL --> DC
    NL --> GDS

    LC --> CM
    QC --> CM
    DC --> CM
    CM --> DB
```

Sources: [src/mcp-json-scada-db/src/tools/collections.ts:46-121](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/collections.ts#L46-L121), [src/mcp-json-scada-db/src/tools/inspect.ts:31-181](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/inspect.ts#L31-L181)

---

## 3. Points Discovery and Retrieval Module

The points module allows agents to discover and inspect telemetry and control points stored in `realtimeData`.

* **`search_points`**: Searches tags by case-insensitive regex on tag name or description, filtered by group, type, origin, alarm, and validity state.
  * Inputs: `filter` (string), `group1` (string), `group2` (string), `type` (digital/analog/string/json), `origin` (supervised/calculated/manual/command), `alarmed` (boolean), `invalid` (boolean), `limit` (integer), `offset` (integer).
  * Outputs: Compact summary array of matching points and total count.
* **`get_point`**: Retrieves the full document for a specific point by tag name or numeric `pointKey` (`_id`).
  * Inputs: `tag` (optional string), `pointKey` (optional number).
  * Outputs: Full JSON document representing the point.

Sources: [src/mcp-json-scada-db/src/tools/points.ts:45-156](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/points.ts#L45-L156)

---

## 4. Commands and Operator Dispatch Module

The commands module handles command dispatching to control points (`origin: command`), validating block states and handling asynchronous delivery verification.

* **`send_command`**: Queues a command for protocol driver dispatch and logs the action in the audit trail (`userActions`).
  * Inputs: `tag` (string), `value` (number), `username` (optional string), `waitSeconds` (integer, 0–10, default 3).
  * Outputs: Text confirmation including queue ID, delivery status, and audit note.

Sources: [src/mcp-json-scada-db/src/tools/commands.ts:29-192](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/commands.ts#L29-L192)

---

## 5. History, Alarms, and Status Module

These modules expose historical timeseries data, active alarms, Sequence of Events (SOE), security observations, and system health status.

* **History Tools (`tools/history.ts`)**: Query historical records (`hist`) by tag and time range with aggregation options.
* **Alarm Tools (`tools/alarms.ts`)**: Query active/unacknowledged alarms and SOE events (`alarmsData`, `soeData`).
* **Status Tools (`tools/status.ts`)**: Inspect process instances, protocol driver runtimes, and system health diagnostics.

Sources: [src/mcp-json-scada-db/src/tools/history.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/history.ts), [src/mcp-json-scada-db/src/tools/status.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/status.ts)

---

## 6. Displays Module

The displays module reads, validates, and manages SCADA SVG displays and their associated point bindings.

* **`get_display` / `list_displays`**: Read SVG display markup and metadata from the configured `JS_MCPJSDB_SVG_DIR` path.
* **`save_display`**: Validates and writes display markup via the AdminUI API.
* **`get_svg_scada_skill`**: Returns parsing rules and binding syntax guides for SCADA SVG markup.

Sources: [src/mcp-json-scada-db/src/tools/displays.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/displays.ts), [src/mcp-json-scada-db/src/tools/skills.ts:110-165](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/skills.ts#L110-L165)

---

## 7. Project and Configuration Management Module

Project and configuration tools manage system-wide assets, user roles, protocol drivers, and connection settings through the AdminUI backend API.

* **Project Tools (`tools/project.ts`)**: Export and import complete SCADA projects.
* **Driver & Connection Tools (`tools/drivers.ts`, `tools/connections.ts`)**: Create, update, and inspect protocol driver instances and connection topologies.

Sources: [src/mcp-json-scada-db/src/tools/project.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/project.ts), [src/mcp-json-scada-db/src/tools/drivers.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/drivers.ts)

---

## 8. IEC 61131 Soft-PLC Tools Module

The IEC 61131 tools interface with the soft-PLC runtime backend (`iec61131.controller.js`), enabling agents to inspect, validate, save, deploy, and roll back soft-PLC projects.

* **`iec61131_list_projects`**: Lists saved and deployed soft-PLC projects along with user permissions (`canEdit`, `canDeploy`).
* **`iec61131_get_project`**: Retrieves project source files, task schedules, state variables, and tag bindings.
* **`iec61131_check`**: Compiles and runs static syntax/semantic checks on project sources.
* **`iec61131_save_project`**: Saves working drafts or new project definitions.
* **`iec61131_deploy`**: Deploys validated project versions to target soft-PLC driver connections.

Sources: [src/mcp-json-scada-db/src/tools/iec61131.ts:1-598](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/iec61131.ts#L1-L598), [src/server_realtime_auth/app/controllers/iec61131.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/iec61131.controller.js)

---
