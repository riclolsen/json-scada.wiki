# Realtime Server and Authentication

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [conf-templates/nginx_http.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/nginx_http.conf)
- [conf-templates/nginx_https.conf](https://github.com/riclolsen/json-scada/blob/master/conf-templates/nginx_https.conf)
- [src/server_realtime_auth/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/AGENTS.md)
- [src/server_realtime_auth/README.md](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/README.md)
- [src/server_realtime_auth/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app-defs.js)
- [src/server_realtime_auth/app/config/auth.config.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js)
- [src/server_realtime_auth/app/controllers/auth.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/auth.controller.js)
- [src/server_realtime_auth/app/middlewares/authJwt.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/middlewares/authJwt.js)
- [src/server_realtime_auth/app/middlewares/index.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/middlewares/index.js)
- [src/server_realtime_auth/app/models/double.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/double.js)
- [src/server_realtime_auth/app/models/index.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/index.js)
- [src/server_realtime_auth/app/models/protocolConnection.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/protocolConnection.model.js)
- [src/server_realtime_auth/app/models/protocolDriverInstance.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/protocolDriverInstance.model.js)
- [src/server_realtime_auth/app/models/role.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/role.model.js)
- [src/server_realtime_auth/app/models/tag.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/tag.model.js)
- [src/server_realtime_auth/app/models/user.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/user.model.js)
- [src/server_realtime_auth/app/models/userAction.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/userAction.model.js)
- [src/server_realtime_auth/app/routes/auth.routes.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/auth.routes.js)
- [src/server_realtime_auth/app/routes/user.routes.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js)
- [src/server_realtime_auth/app/services/command-guard.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/command-guard.js)
- [src/server_realtime_auth/app/services/user-rights.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/user-rights.js)
- [src/server_realtime_auth/graphql-server.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/graphql-server.js)
- [src/server_realtime_auth/index.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js)
- [src/server_realtime_auth/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/load-config.js)
- [src/server_realtime_auth/proxy-utils.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/proxy-utils.js)
- [src/server_realtime_auth/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/simple-logger.js)
- [src/server_realtime_auth/userActionsQueue.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/userActionsQueue.js)
- [src/updateUser/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/updateUser/AGENTS.md)
- [src/updateUser/README.md](https://github.com/riclolsen/json-scada/blob/master/src/updateUser/README.md)
- [src/updateUser/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/updateUser/app-defs.js)
- [src/updateUser/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/updateUser/load-config.js)
- [src/updateUser/package.json](https://github.com/riclolsen/json-scada/blob/master/src/updateUser/package.json)
- [src/updateUser/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/updateUser/simple-logger.js)
- [src/updateUser/updateUser.js](https://github.com/riclolsen/json-scada/blob/master/src/updateUser/updateUser.js)

</details>



The `server_realtime_auth` service serves as the central gateway for JSON-SCADA. It provides a secure Express-based HTTP server managing real-time data access, user authentication, role-based access control (RBAC), and system configuration. It exposes an OPC-UA inspired JSON API (`/Invoke/`), an Apollo GraphQL API (`/apollo`), WebSocket connections, and secure proxying for downstream visualization and automation tools like Grafana, Metabase, Node-RED, n8n, and log viewers.

Sources: [src/server_realtime_auth/index.js:1-160](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L1-L160), [src/server_realtime_auth/README.md:1-20](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/README.md#L1-L20), [src/server_realtime_auth/AGENTS.md:1-20](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/AGENTS.md#L1-L20)

## Server Architecture and Endpoints

The server is implemented as a Node.js Express application (`src/server_realtime_auth/index.js`). It binds to an IP address and port defined by environment variables `JS_IP_BIND` (default `127.0.0.1`) and `JS_HTTP_PORT` (default `8080`) [src/server_realtime_auth/index.js:21-22](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L21-L22).

### Core Access Points
*   **`/Invoke/`**: The primary OPC-UA inspired API endpoint handling read/write requests for real-time SCADA tags [src/server_realtime_auth/index.js:34](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L34), [src/server_realtime_auth/README.md:50-53](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/README.md#L50-L53).
*   **`/GetFile`**: API access point for retrieving files stored in MongoDB GridFS using `GridFSBucket` [src/server_realtime_auth/index.js:35, 58](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L35).
*   **`/queryJSON`**: Endpoint executing custom PostgreSQL queries returning structured JSON via the shared pool (`getPgPool`) [src/server_realtime_auth/index.js:39, 60, 71](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L39).
*   **`/apollo`**: Apollo GraphQL server entry point [src/server_realtime_auth/index.js:44, 73](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L44).

### Static File Serving and Guards
*   **AdminUI**: Vite-built static files served from `../AdminUI/dist` at the root route `/` [src/server_realtime_auth/app/routes/user.routes.js:189-199](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L189-L199).
*   **SVG Displays**: Served from `../../svg` under `/svg` with `displayGuard` enforcing user-specific `displayList` access restrictions [src/server_realtime_auth/app/routes/user.routes.js:159-180](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L159-L180).
*   **SVG Editor**: Served from `../svgedit/dist/editor` at `/svgedit` [src/server_realtime_auth/app/routes/user.routes.js:182-186](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L182-L186).

### Reverse Proxies and WebSocket Connections
Proxied routes handle external UI applications via `proxy-utils.js`:
*   **Grafana**: Proxied from `/grafana` via `httpProxy` with `addXWebAuthUser` middleware [src/server_realtime_auth/app/routes/user.routes.js:35-44](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L35-L44), [src/server_realtime_auth/app/controllers/auth.controller.js:62-66](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/auth.controller.js#L62-L66).
*   **Metabase**: Proxied from `/metabase` via `httpProxy` [src/server_realtime_auth/app/routes/user.routes.js:47-55](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L47-L55).
*   **Node-RED**: Proxied from `/nodered` restricted to admin users (`authJwt.isAdmin`), with WebSocket upgrades managed through `attachNoderedUpgrade` [src/server_realtime_auth/app/routes/user.routes.js:57-68](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L57-L68), [src/server_realtime_auth/proxy-utils.js:160-167](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/proxy-utils.js#L160-L167).
*   **n8n**: Proxied from `/n8n` restricted to admin users with WebSocket upgrades via `attachN8nUpgrade` [src/server_realtime_auth/app/routes/user.routes.js:70-81](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L70-L81).
*   **Log.io / Dozzle**: Proxied from `/log-io` restricted to admin users with socket transport support [src/server_realtime_auth/app/routes/user.routes.js:83-106](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L83-L106).
*   **Supervisor**: Proxied from `/supervisor` restricted to admin users for process management [src/server_realtime_auth/app/routes/user.routes.js:108-127](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L108-L127).

Title: "Server Routing and Code Entity Mapping"
```mermaid
graph TD
    Client["Client browser"] -->|HTTP Request| IndexJs["index.js (express app)"]
    IndexJs -->|"/Invoke/"| UserRoutes["user.routes.js"]
    IndexJs -->|"/apollo"| GqlServer["graphql-server.js (ApolloServer)"]
    UserRoutes -->|authJwt.verifyToken| AuthJwt["app/middlewares/authJwt.js"]
    UserRoutes -->|proxy middleware| ProxyUtils["proxy-utils.js"]
    ProxyUtils -->|createPrefixedProxy| ExternalServices["Grafana / Node-RED / n8n"]
```
Sources: [src/server_realtime_auth/index.js:21-72](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L21-L72), [src/server_realtime_auth/app/routes/user.routes.js:35-146](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/user.routes.js#L35-L146), [src/server_realtime_auth/proxy-utils.js:21-174](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/proxy-utils.js#L21-L174)

## Authentication, JWT, and LDAP Integration

JSON-SCADA implements JWT-based authentication combined with local MongoDB records and optional LDAP/Active Directory integration (`src/server_realtime_auth/app/controllers/auth.controller.js`, `src/server_realtime_auth/app/middlewares/authJwt.js`).

### JWT Flow and RBAC
1.  **Signin**: Clients authenticate via `controller.signin` (`src/server_realtime_auth/app/controllers/auth.controller.js`). Tokens are signed using the `HS256` algorithm (`config.secret`) [src/server_realtime_auth/app/middlewares/authJwt.js:32-48](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/middlewares/authJwt.js#L32-L48). If `JS_JWT_SECRET` is unset, a random per-process secret is assigned [src/server_realtime_auth/index.js:77-85](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L77-L85).
2.  **Verification**: `authJwt.verifyToken` validates token signatures and queries current user rights via `UserRights.getCurrentRights(decoded)` [src/server_realtime_auth/app/middlewares/authJwt.js:63-112](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/middlewares/authJwt.js#L63-L112). Rights are cached briefly (10-second cache with in-flight request sharing) and invalidated when user/role definitions change [src/server_realtime_auth/AGENTS.md:16](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/AGENTS.md#L16).
3.  **Signout**: `controller.signout` clears user sessions [src/server_realtime_auth/app/routes/auth.routes.js:18](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/routes/auth.routes.js#L18).

### LDAP Integration
When enabled (`JS_LDAP_ENABLED`), user directory authentication is handled via the `ldapts` library [src/server_realtime_auth/package.json:20](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/package.json#L20), [src/server_realtime_auth/index.js:86-146](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L86-L146). Group mappings map directory groups to JSON-SCADA roles through `JS_LDAP_GROUP_MAPPING` [src/server_realtime_auth/index.js:130-136](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L130-L136). LDAP sessions are capped by `ldap.maxSessionHours` [src/server_realtime_auth/AGENTS.md:16](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/AGENTS.md#L16).

Sources: [src/server_realtime_auth/app/controllers/auth.controller.js:28-57](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/auth.controller.js#L28-L57), [src/server_realtime_auth/app/middlewares/authJwt.js:32-134](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/middlewares/authJwt.js#L32-L134), [src/server_realtime_auth/AGENTS.md:16](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/AGENTS.md#L16)

## OPC-UA Inspired API (`/Invoke/`)

The `/Invoke/` endpoint mimics the OPC-UA Reference Server Web API specification, allowing web UI clients and external tools to query and control real-time tags using numeric service identifiers [src/server_realtime_auth/README.md:50-60](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/README.md#L50-L60).

### Supported Service IDs
| ServiceId | Name | Description |
| :--- | :--- | :--- |
| **629** | **Read** | Reads attributes (Value, Quality, SourceTimestamp, `_Properties`) for specified `NodeIds` from `realtimeData` [src/server_realtime_auth/README.md:61-145](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/README.md#L61-L145). |
| **671** | **Write** | Writes values/commands to nodes, placing commands into `commandsQueue` via `command-guard.js` [src/server_realtime_auth/README.md:149-195](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/README.md#L149-L195), [src/server_realtime_auth/app/services/command-guard.js:1-40](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/command-guard.js#L1-L40). |

### Command Safety and Execution
Write requests are validated by `command-guard.js` (`findCommandPoint`, `commandRefusal`, `canSeeCommand`), which enforces station-access checks, blocked-command flags, and supervisory restrictions before queueing commands [src/server_realtime_auth/AGENTS.md:17](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/AGENTS.md#L17).

Title: "OPC API and Command Guard Execution Flow"
```mermaid
graph LR
    ClientRequest["Client POST /Invoke/"] --> AuthCheck["authJwt.verifyToken authJwt.js"]
    AuthCheck --> OpciApiHandler["opcApi handler"]
    OpciApiHandler --> ReadService["ServiceId 629 Read tag.model.js"]
    OpciApiHandler --> WriteService["ServiceId 671 Write command-guard.js"]
    WriteService --> CommandQueue["commandsQueue Collection"]
```
Sources: [src/server_realtime_auth/index.js:32-45](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L32-L45), [src/server_realtime_auth/graphql-server.js:25-73](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/graphql-server.js#L25-L73), [src/server_realtime_auth/app/services/command-guard.js:1-40](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/command-guard.js#L1-L40), [src/server_realtime_auth/app/models/tag.model.js:1-84](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/tag.model.js#L1-L84)

## GraphQL API and Custom Queries

### Apollo GraphQL Server (`/apollo`)
The Apollo server instance (`src/server_realtime_auth/graphql-server.js`, mounted at `/apollo`) exposes queries and mutations mirroring the capabilities of the `/Invoke/` API [src/server_realtime_auth/graphql-server.js:1-40](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/graphql-server.js#L1-L40). It implements custom scalar types (`DateTime`, `JSONValue`) and types covering tags, alarms, historical data, user actions, roles, and protocol connections.

### Security and Complexity Controls
*   **`depthLimitRule`**: Enforces maximum query depth (`MaxQueryDepth`), operation selections (`MaxQuerySelections`), root fields (`MaxRootFields`), and total row budgets (`MaxOperationRows`) to prevent denial-of-service via expensive queries [src/server_realtime_auth/graphql-server.js:55-160](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/graphql-server.js#L55-L160).
*   **Historian Integration**: Resolves time-series history queries against PostgreSQL/TimescaleDB pools (`getPgPool`) [src/server_realtime_auth/graphql-server.js:31, 160-165](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/graphql-server.js#L31).

### PostgreSQL Custom Queries
The `/queryJSON` endpoint utilizes `GetQueryPostgresql` (`customJsonQueries.js`) to execute predefined or parameterized SQL queries against PostgreSQL and return formatted JSON arrays [src/server_realtime_auth/index.js:39, 71](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L39).

Sources: [src/server_realtime_auth/graphql-server.js:1-182](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/graphql-server.js#L1-L182), [src/server_realtime_auth/index.js:39-72](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/index.js#L39-L72)

## Audit Logging and Configuration Management

Administrative changes, tag edits, and role modifications are tracked via `UserActionsQueue` and written to the `userActions` collection [src/server_realtime_auth/userActionsQueue.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/userActionsQueue.js).

The controller module `auth.controller.js` exposes secured administrative REST endpoints for:
*   **Tags & Protocol Connections**: CRUD operations on `Tag`, `ProtocolConnection`, and `ProtocolDriverInstance` models [src/server_realtime_auth/app/controllers/auth.controller.js:88-150](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/auth.controller.js#L88-L150), [src/server_realtime_auth/app/models/protocolConnection.model.js:4-25](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/protocolConnection.model.js#L4-L25).
*   **Users & Roles**: User provisioning, role assignment, and password management with strict allowlist validation (`USER_UPDATE_FIELDS`, `ROLE_UPDATE_FIELDS`) [src/server_realtime_auth/app/controllers/auth.controller.js:80-165](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/auth.controller.js#L80-L165).

Sources: [src/server_realtime_auth/app/controllers/auth.controller.js:20-191](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/auth.controller.js#L20-L191), [src/server_realtime_auth/app/models/protocolConnection.model.js:4-25](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/protocolConnection.model.js#L4-L25), [src/server_realtime_auth/userActionsQueue.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/userActionsQueue.js)

---
