# OPC-UA Client/Server

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/OPC-UA-Client-Go/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md)
- [src/OPC-UA-Client-Go/DEVIATIONS.md](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/DEVIATIONS.md)
- [src/OPC-UA-Client-Go/README.md](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/README.md)
- [src/OPC-UA-Client-Go/autotag.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/autotag.go)
- [src/OPC-UA-Client-Go/autotag_test.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/autotag_test.go)
- [src/OPC-UA-Client-Go/browse.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go)
- [src/OPC-UA-Client-Go/cmd/opcualoadgen/main.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/cmd/opcualoadgen/main.go)
- [src/OPC-UA-Client-Go/config.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/config.go)
- [src/OPC-UA-Client-Go/diagnostics_test.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/diagnostics_test.go)
- [src/OPC-UA-Client-Go/engmeta_test.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/engmeta_test.go)
- [src/OPC-UA-Client-Go/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/go.mod)
- [src/OPC-UA-Client-Go/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/go.sum)
- [src/OPC-UA-Client-Go/main.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go)
- [src/OPC-UA-Client-Go/mongo_commands.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/mongo_commands.go)
- [src/OPC-UA-Client-Go/mongo_update.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/mongo_update.go)
- [src/OPC-UA-Client-Go/mongo_update_size_test.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/mongo_update_size_test.go)
- [src/OPC-UA-Client-Go/redundancy.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/redundancy.go)
- [src/OPC-UA-Client-Go/session.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/session.go)
- [src/OPC-UA-Client-Go/startup.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/startup.go)
- [src/OPC-UA-Client-Go/subscribe.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/subscribe.go)
- [src/OPC-UA-Client-Go/tags_creation.go](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/tags_creation.go)
- [src/OPC-UA-Server/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/AGENTS.md)
- [src/OPC-UA-Server/README.md](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/README.md)
- [src/OPC-UA-Server/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/app-defs.js)
- [src/OPC-UA-Server/index.js](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js)
- [src/OPC-UA-Server/package.json](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/package.json)
- [src/OPC-UA-Server/secevents.js](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/secevents.js)
- [src/OPC-UA-Server/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/simple-logger.js)
- [src/OPC-UA-Server/test-history.js](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/test-history.js)
- [src/OPC-UA-Server/test-secevents.js](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/test-secevents.js)
- [src/alarm_beep/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/app-defs.js)
- [src/alarm_beep/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/simple-logger.js)

</details>



The purpose of this guide is to provide comprehensive technical documentation of the OPC-UA driver implementation in JSON-SCADA, covering both the high-performance Go-based Client (`src/OPC-UA-Client-Go`) for industrial data acquisition and the extensible Node.js Server (`src/OPC-UA-Server`) for exposing internal real-time data to external OPC-UA clients.

Sources: [src/OPC-UA-Client-Go/README.md:1-22](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/README.md#L1-L22), [src/OPC-UA-Server/index.js:1-18](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js#L1-L18)

---

## OPC-UA Client (Data Acquisition)

The OPC-UA Client is a pure-Go driver built on the `gopcua` library (via the `github.com/riclolsen/opcua` fork) [src/OPC-UA-Client-Go/README.md:6-8](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/README.md#L6-L8). It connects to one or more OPC UA servers, discovers their address spaces, creates JSON-SCADA tags, subscribes to points for value changes, and executes operator commands [src/OPC-UA-Client-Go/README.md:10-21](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/README.md#L10-L21).

### System Data Flow and Code Entity Mapping (Client)

The Go client driver coordinates multiple background routines (`main.go`, `mongoUpdateLoop()`, `commandsLoop()`, and connection loops) to ingest real-time data and push updates to MongoDB [src/OPC-UA-Client-Go/main.go:48-83](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L48-L83).

**Diagram: OPC-UA Client Code Entity Space**
```mermaid
graph TD
    subgraph "GoRuntimeSpace" ["Go Runtime Space"]
        main["main.go"] --> loadConnections["loadConnections()"]
        main --> mongoUpdateLoop["mongo_update.go: mongoUpdateLoop()"]
        main --> commandsLoop["mongo_commands.go: commandsLoop()"]
        main --> connectionLoop["session.go: connectionLoop()"]

        connectionLoop --> browseFullAddressSpace["browse.go: browseFullAddressSpace()"]
        connectionLoop --> setupSubscriptions["subscribe.go: setupSubscriptions()"]
        setupSubscriptions --> notificationPump["subscribe.go: notificationPump()"]

        notificationPump --> enqueueValue["mongo_update.go: enqueueValue()"]
        mongoUpdateLoop --> updateCycle["mongo_update.go: updateCycle()"]
    end

    subgraph "DatabaseSpace" ["MongoDB Layer"]
        loadConnections --> protocolConnections["protocolConnections"]
        updateCycle --> realtimeData["realtimeData"]
        commandsLoop --> commandsQueue["commandsQueue"]
    end
```
Sources: [src/OPC-UA-Client-Go/main.go:48-83](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L48-L83), [src/OPC-UA-Client-Go/browse.go:67-72](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L67-L72), [src/OPC-UA-Client-Go/subscribe.go:1-50](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/subscribe.go#L1-L50), [src/OPC-UA-Client-Go/mongo_update.go:1-50](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/mongo_update.go#L1-L50)

### Key Functions and Classes

| Entity | Role |
| :--- | :--- |
| `main.go` | Handles startup, configuration loading, and initializes goroutines for redundancy, MongoDB updates, commands, and connections [src/OPC-UA-Client-Go/main.go:48-83](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L48-L83). |
| `browseFullAddressSpace()` | Walks the OPC-UA server's address space to discover nodes, building a browse path for each [src/OPC-UA-Client-Go/browse.go:67-70](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L67-L70). |
| `setupSubscriptions()` | Creates subscriptions on a fresh session, either a single subscription for all items (if `AutoCreateTags` is on) or multiple subscriptions based on publishing intervals [src/OPC-UA-Client-Go/AGENTS.md:41](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L41). |
| `enqueueValue()` / `updateCycle()` | Queues acquired values and flushes them in bulk updates via `mongoUpdateLoop()` into `realtimeData` [src/OPC-UA-Client-Go/AGENTS.md:44](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L44). |
| `initRedundancy()` | Configures the redundancy controller to track connection heartbeats and gate command execution [src/OPC-UA-Client-Go/AGENTS.md:48](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L48). |

Sources: [src/OPC-UA-Client-Go/main.go:48-83](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L48-L83), [src/OPC-UA-Client-Go/browse.go:67-70](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L67-L70), [src/OPC-UA-Client-Go/AGENTS.md:41-48](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L41-L48)

### Auto-Tag Creation and Browsing

When `autoCreateTags` is enabled in the connection configuration [src/OPC-UA-Client-Go/README.md:124-129](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/README.md#L124-L129), the driver browses the full address space of the remote server using `browseFullAddressSpace()` [src/OPC-UA-Client-Go/browse.go:67-70](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L67-L70). It uses bounds traversal depth and reference limits [src/OPC-UA-Client-Go/browse.go:41-42](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L41-L42). If a server responds with an encoding limit error, batch sizes are dynamically halved to complete discovery [src/OPC-UA-Client-Go/browse.go:114-129](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L114-L129).

Sources: [src/OPC-UA-Client-Go/README.md:124-129](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/README.md#L124-L129), [src/OPC-UA-Client-Go/browse.go:41-42](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L41-L42), [src/OPC-UA-Client-Go/browse.go:67-70](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L67-L70), [src/OPC-UA-Client-Go/browse.go:114-129](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/browse.go#L114-L129)

### Subscription Management and Notification Pump

The driver establishes subscriptions via `setupSubscriptions()` [src/OPC-UA-Client-Go/AGENTS.md:41](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L41). When `AutoCreateTags` is active, a single subscription holds all monitored items at `AutoCreateTagPublishingInterval` [src/OPC-UA-Client-Go/README.md:125-127](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/README.md#L125-L127). Otherwise, items are grouped by distinct publishing intervals [src/OPC-UA-Client-Go/config.go:155-160](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/config.go#L155-L160). Monitored items handle flood protection, enforcing a rate limit of up to 200 values per second per item [src/OPC-UA-Client-Go/AGENTS.md:31](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L31).

Sources: [src/OPC-UA-Client-Go/README.md:125-127](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/README.md#L125-L127), [src/OPC-UA-Client-Go/config.go:155-160](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/config.go#L155-L160), [src/OPC-UA-Client-Go/AGENTS.md:31,41](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L31)

### Security and Redundancy Control

The client supports secure connections and certificate handling through `security.go` [src/OPC-UA-Client-Go/AGENTS.md:34](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L34). Authentication options and `SecurityFromEndpoint` are applied in the correct sequence to ensure proper policy configuration [src/OPC-UA-Client-Go/AGENTS.md:81-83](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L81-L83). Redundancy is managed via `initRedundancy()` using `jsredundancy` [src/OPC-UA-Client-Go/main.go:70-71](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L70-L71). Both active and standby nodes execute data acquisition and write to MongoDB, while command execution is gated by active node status [src/OPC-UA-Client-Go/AGENTS.md:48](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L48). Connection stats and heartbeats are updated periodically via `updateConnectionStats` [src/OPC-UA-Client-Go/AGENTS.md:61](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L61).

Sources: [src/OPC-UA-Client-Go/AGENTS.md:34,48,61,81-83](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L34), [src/OPC-UA-Client-Go/main.go:70-71](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L70-L71)

### Command Execution and MongoDB Updates

The `commandsLoop()` routine monitors the `commandsQueue` collection via a MongoDB change stream and dispatches write and method call commands to the OPC-UA server [src/OPC-UA-Client-Go/main.go:74](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L74). Checked numeric conversions are performed in `commandconv.go` to ensure type safety and parity with reference implementations [src/OPC-UA-Client-Go/AGENTS.md:47](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L47). Acquired values are buffered and flushed in bulk via `mongoUpdateLoop()` using unacknowledged writes for high throughput [src/OPC-UA-Client-Go/main.go:73](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L73), [src/OPC-UA-Client-Go/AGENTS.md:44](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L44).

Sources: [src/OPC-UA-Client-Go/main.go:73-74](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/main.go#L73-L74), [src/OPC-UA-Client-Go/AGENTS.md:44,47](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Client-Go/AGENTS.md#L44)

---

## OPC-UA Server (Data Exposure)

The OPC-UA Server is implemented in Node.js using the `node-opcua` library [src/OPC-UA-Server/index.js:22-34](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js#L22-L34). It acts as a gateway, exposing the `realtimeData` collection as a standard OPC-UA address space.

### Code Entity Mapping (Server)

**Diagram: OPC-UA Server Implementation Mapping**
```mermaid
graph TD
    subgraph "NodeJSProcess" ["Node.js Process (OPC-UA Server)"]
        indexjs["index.js: Main Entry"]
        OPCUAServer["node-opcua: OPCUAServer"]
        shutdownServers["index.js: shutdownServers()"]
        loadConfig["load-config.js: LoadConfig()"]
    end

    subgraph "AddressSpace" ["OPC-UA Address Space"]
        Folder["Namespace Folder"]
        Variable["OPC-UA Variable (Tag)"]
    end

    subgraph "MongoDBCollections" ["MongoDB Collections"]
        rtCollection["realtimeData"]
        cmdCollection["commandsQueue"]
        connsCollection["protocolConnections"]
    end

    indexjs --> loadConfig
    loadConfig --> connsCollection
    indexjs --> OPCUAServer
    OPCUAServer -- "Read/Watch" --> rtCollection
    OPCUAServer -- "Write/Command" --> cmdCollection
    indexjs --> shutdownServers
```
Sources: [src/OPC-UA-Server/index.js:57-132](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js#L57-L132), [src/OPC-UA-Server/load-config.js:39-40](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/load-config.js#L39-L40)

### Server Implementation Details and Lifecycle
*   **Address Space Construction**: The server browses active connections and tags from MongoDB, constructing an OPC-UA address space that maps real-time tags to nodes using `node-opcua` types (`Variant`, `DataType`, `DataValue`) [src/OPC-UA-Server/index.js:22-34](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js#L22-L34), [src/OPC-UA-Server/README.md:1-12](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/README.md#L1-L12).
*   **Keep-Alive & Statistics**: A background interval updates instance keep-alive records and connection stats (`isConnected`, session count) in MongoDB every 5 seconds [src/OPC-UA-Server/index.js:67-112](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js#L67-L112).
*   **Configuration & Lifecycle**: Configuration is loaded via `LoadConfig()` and MongoDB connection options are established via `getMongoConnectionOptions()` [src/OPC-UA-Server/index.js:38-39](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js#L38-L39). Graceful shutdown of all server channels and database connections is managed via `shutdownServers()` and signal listeners (`SIGINT`, `SIGTERM`) [src/OPC-UA-Server/index.js:114-167](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js#L114-L167).

Sources: [src/OPC-UA-Server/index.js:22-39,67-167](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/index.js#L22-L39), [src/OPC-UA-Server/README.md:1-12](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/README.md#L1-L12)

---
