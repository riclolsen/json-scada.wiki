# MCP Server for AI Assistants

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



This section documents the `mcp-json-scada-db` Model Context Protocol (MCP) server [src/mcp-json-scada-db/README.md:1-3](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L1-L3). The MCP server acts as an integration bridge, enabling AI models (such as Claude, Cline, Cursor, and Copilot) to inspect real-time SCADA data, query historical and event records, dispatch control commands, inspect system health, manage soft-PLC projects, and interact with network analysis tools [src/mcp-json-scada-db/AGENTS.md:3-6](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L3-L6).

For detailed cataloging of individual tools, inputs, and outputs, see [MCP Tool Reference](/riclolsen/json-scada/wiki/MCP-Tool-Reference). For details on agent skill trees and documentation wiring, see [Agent Skills and Documentation Contracts](/riclolsen/json-scada/wiki/Agent-Skills-and-Documentation-Contracts).

---

## Architecture, Transports, and Deployment Modes

The MCP server is built using the TypeScript MCP SDK v2 (`@modelcontextprotocol/server`) and supports both `stdio` and HTTP streamable transports [src/mcp-json-scada-db/AGENTS.md:19-20](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L19-L20). It implements protocol revision `2026-07-28` with backward compatibility for older clients [src/mcp-json-scada-db/README.md:31](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L31).

```mermaid
graph TD
    Client["AI_Client_MCP_Revision_2026-07-28"] -->|"stdio_or_HTTP_Stream"| Server["buildServer_src/mcp-server.ts"]
    Server -->|"Direct_Read"| Mgr["ConnectionManager_src/jsonscada/connection-manager.ts"]
    Server -->|"Admin_Operations"| Admin["AdminApiClient_src/jsonscada/admin-api.ts"]
    Mgr -->|"MongoDB"| DB["MongoDB_realtimeData_hist_soeData"]
    Admin -->|"REST_API"| Auth["server_realtime_auth_Invoke_auth"]

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.1: MCP Server architectural data flow bridging transport layers to MongoDB and Admin APIs.*

Sources: [src/mcp-json-scada-db/src/mcp-server.ts:18-85](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts#L18-L85), [src/mcp-json-scada-db/README.md:31-36](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L31-L36)

---

## Redundancy and Execution Context

Unlike traditional protocol drivers or data processors that register process instances and participate in active/standby elections, `mcp-json-scada-db` features **no redundancy control** [src/mcp-json-scada-db/README.md:25-27](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L25-L27). It remains constantly active and may execute concurrently across multiple nodes in a redundant cluster, serving local client connections independently [src/mcp-json-scada-db/README.md:27](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L27).

Service settings are dynamically loaded from MongoDB (`systemSettings` collection via `server_realtime_auth`), taking precedence over environment configuration variables [src/mcp-json-scada-db/AGENTS.md:21](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L21).

```mermaid
graph TD
    Start["Environment_Variables_JS_MCPJSDB_"] --> LoadSettings["applyServiceSettings_service-settings.ts"]
    LoadSettings --> ReadMongo["Query_systemSettings_key_mcpServer"]
    ReadMongo --> InitMgr["ConnectionManager_and_AdminApiClient"]
    InitMgr --> RegisterTools["registerPointsTools_and_OtherModules"]

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 7.2: Initialization sequence loading persisted service settings and registering MCP capability modules.*

Sources: [src/mcp-json-scada-db/AGENTS.md:21](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L21), [src/mcp-json-scada-db/src/mcp-server.ts:65-128](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts#L65-L128)

---

## Tool Categories and Sub-Modules

The server registers modular tool sets covering point discovery, history queries, alarm management, operator actions, calculation authoring, IEC 61131-3 soft-PLC runtimes, and CIM-EMS power applications [src/mcp-json-scada-db/README.md:7-23](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L7-L23).

For full input/output schemas and parameter lists for each tool module (`collections`, `points`, `commands`, `history`, `status`, `displays`, `project`, `iec61131`), see [MCP Tool Reference](/riclolsen/json-scada/wiki/MCP-Tool-Reference).

Sources: [src/mcp-json-scada-db/README.md:7-24](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L7-L24), [src/mcp-json-scada-db/src/mcp-server.ts:28-64](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts#L28-L64)

---

## Agent Skills and Documentation Contracts

The server exposes built-in and repository-level skill catalogs (`io.modelcontextprotocol/skills`), providing markdown-based documentation contracts (`SKILL.md`) for workflows such as SVG display markup (`svg-scada`), IEC 61131-3 programming, and protocol driver configuration [src/mcp-json-scada-db/README.md:37-48](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L37-L48).

For details on skill tree hierarchies, AGENTS.md DOX work contracts, and manifest verification, see [Agent Skills and Documentation Contracts](/riclolsen/json-scada/wiki/Agent-Skills-and-Documentation-Contracts).

Sources: [src/mcp-json-scada-db/README.md:37-49](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L37-L49), [src/mcp-json-scada-db/AGENTS.md:34-37](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L34-L37)

---
