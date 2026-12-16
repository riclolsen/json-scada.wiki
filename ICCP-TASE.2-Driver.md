# ICCP/TASE.2 Driver

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/iccp/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md)
- [src/iccp/iccp-client/.gitignore](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/.gitignore)
- [src/iccp/iccp-client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/README.md)
- [src/iccp/iccp-client/app-defs.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/app-defs.go)
- [src/iccp/iccp-client/config.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/config.go)
- [src/iccp/iccp-client/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/go.mod)
- [src/iccp/iccp-client/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/go.sum)
- [src/iccp/iccp-client/iccp-client-linux-amd64](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/iccp-client-linux-amd64)
- [src/iccp/iccp-client/iccp-client-linux-arm64](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/iccp-client-linux-arm64)
- [src/iccp/iccp-client/iccp-client.exe](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/iccp-client.exe)
- [src/iccp/iccp-client/integration_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/integration_test.go)
- [src/iccp/iccp-client/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/main.go)
- [src/iccp/iccp-client/main_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/main_test.go)
- [src/iccp/iccp-server/.gitignore](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/.gitignore)
- [src/iccp/iccp-server/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md)
- [src/iccp/iccp-server/app-defs.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/app-defs.go)
- [src/iccp/iccp-server/config.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/config.go)
- [src/iccp/iccp-server/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/go.mod)
- [src/iccp/iccp-server/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/go.sum)
- [src/iccp/iccp-server/iccp-server-linux-amd64](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/iccp-server-linux-amd64)
- [src/iccp/iccp-server/iccp-server-linux-arm64](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/iccp-server-linux-arm64)
- [src/iccp/iccp-server/iccp-server.exe](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/iccp-server.exe)
- [src/iccp/iccp-server/integration_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/integration_test.go)
- [src/iccp/iccp-server/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/main.go)
- [src/iccp/iccp-server/main_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/main_test.go)

</details>



## Purpose and Scope

The ICCP/TASE.2 driver package provides Inter-Control Center Communications Protocol (ICCP, standardized as IEC 60870-6 / TASE.2) client and server services for the JSON-SCADA platform [src/iccp/AGENTS.md:1-5](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L1-L5). Written in Go, it enables interoperability and secure real-time data exchange with utility control center systems, balancing clients, servers, bilateral tables, data sets, transfer sets, and transport configurations [src/iccp/AGENTS.md:1-5](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L1-L5), [src/iccp/iccp-server/README.md:1-29](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L1-L29).

Sources: [src/iccp/AGENTS.md:1-5](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L1-L5), [src/iccp/iccp-server/README.md:1-29](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L1-L29)

---

## Architecture and Sub-Projects

The ICCP package is divided into two primary independent standalone microservices alongside a core protocol library:
- `iccp-client/`: Initiates connections to remote ICCP servers, publishes incoming updates to MongoDB, and processes command queues [src/iccp/AGENTS.md:18-19](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L18-L19), [src/iccp/iccp-client/main.go:162-171](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/main.go#L162-L171).
- `iccp-server/`: Exposes real-time SCADA data from MongoDB to remote ICCP clients, handling bilateral table enforcement and transfer sets [src/iccp/AGENTS.md:20](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L20), [src/iccp/iccp-server/README.md:11-37](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L11-L37).
- `tase2/`: The underlying proprietary TASE.2 communication library (closed-source, native Go) [src/iccp/AGENTS.md:21](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L21).

Sources: [src/iccp/AGENTS.md:18-21](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L18-L21), [src/iccp/iccp-server/README.md:11-37](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L11-L37), [src/iccp/iccp-client/main.go:162-171](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/main.go#L162-L171)

---

## Configuration Format

Both drivers read their runtime parameters, protocol driver instance parameters, and connection definitions from MongoDB collections (`protocolDriverInstances` and `protocolConnections`) as well as global JSON configurations [src/iccp/iccp-server/config.go:39-97](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/config.go#L39-L97), [src/iccp/iccp-server/README.md:40-116](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L40-L116).

### Driver Instance Model

An instance configuration document in `protocolDriverInstances` defines runtime settings, active node lists, and logging levels [src/iccp/iccp-server/README.md:40-60](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L40-L60):

```javascript
db.protocolDriverInstances.insert({
    protocolDriver: "ICCP_SERVER",
    protocolDriverInstanceNumber: 1,
    enabled: true,
    logLevel: 1,
    nodeNames: [],
    keepProtocolRunningWhileInactive: false
});
```

The corresponding Go type `protocolDriverInstance` matches this schema [src/iccp/iccp-server/config.go:58-69](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/config.go#L58-L69).

### Protocol Connection Model

Connection settings define TCP bindings, AP Titles, AE qualifiers, security credentials, and bilateral table parameters in `protocolConnections` [src/iccp/iccp-server/config.go:71-97](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/config.go#L71-L97), [src/iccp/iccp-server/README.md:61-116](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L61-L116):

```javascript
db.protocolConnections.insert({
    protocolDriver: "ICCP_SERVER",
    protocolDriverInstanceNumber: 1,
    protocolConnectionNumber: 32,
    name: "ICCP_Server_1",
    description: "ICCP/TASE.2 Server",
    enabled: true,
    commandsEnabled: true,
    ipAddressLocalBind: "0.0.0.0:102",
    ipAddresses: ["192.168.1.10"],
    topics: ["KAW2", "KOR1"],
    timeoutMs: 15000,
    localApTitle: "1.1.999.1",
    localAeQualifier: 12,
    remoteApTitle: "1.1.999.2",
    remoteAeQualifier: 12,
    useSecurity: false,
    password: "",
    localCertFilePath: "",
    privateKeyFilePath: "",
    rootCertFilePath: "",
    chainValidation: false,
    peerIdentification: true,
    stats: {}
});
```

Sources: [src/iccp/iccp-server/config.go:39-97](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/config.go#L39-L97), [src/iccp/iccp-server/README.md:40-116](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L40-L116)

---

## Bilateral Tables, Data Sets, and Transfer Sets

ICCP data exchange is organized around bilateral tables, Named Variable Lists (NVLs / Data Sets), and Data Set Transfer Sets (DSTS) [src/iccp/iccp-server/README.md:25-29](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L25-L29):

- **Domains & Tags**: Domains are mapped dynamically from the `group1` property of tags found in the `realtimeData` MongoDB collection [src/iccp/iccp-server/README.md:15-18](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L15-L18).
- **Topics Isolation**: The `topics` array restricts exposed tags and control points per connection. When `remoteApTitle` is specified, bilateral table rules are strictly enforced for discovery, reads, and writes [src/iccp/iccp-server/README.md:102](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L102).
- **Transfer Sets**: Supports periodic, integrity, and change-based (report-by-exception) reporting groups to push live updates to clients when change stream events trigger [src/iccp/iccp-server/README.md:28-29](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L28-L29).

Sources: [src/iccp/iccp-server/README.md:15-29](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L15-L29), [src/iccp/iccp-server/README.md:102](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/README.md#L102)

---

## Prebuilt Binaries and Repository Policy

Because the `tase2` underlying communication library is proprietary and closed-source, prebuilt binaries for client and server (`iccp-client.exe`, `iccp-server.exe`, `iccp-client-linux-amd64`, `iccp-server-linux-amd64`, `iccp-client-linux-arm64`, `iccp-server-linux-arm64`) are committed directly to the repository [src/iccp/AGENTS.md:24](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L24). Installers deploy these binaries directly, while development builds check and compile via standalone modules (`GOWORK=off`) [src/iccp/AGENTS.md:24-25](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L24-L25).

Sources: [src/iccp/AGENTS.md:24-25](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L24-L25)

---

## Implementation Architecture and Data Flow

```mermaid
graph TD
    subgraph "Natural Space: MongoDB"
        A["realtimeData Collection"] -->|Change Stream| B["iccp-server main.go"]
        C["commandsQueue Collection"] -->|Change Stream / Watcher| D["iccp-client main.go"]
    end

    subgraph "Code Entity Space: Go Runtime"
        B --> E["tase2.Server"]
        D --> F["tase2.Client"]
        E -->|Bilateral Table / NVL| G["TCP / TLS Endpoint"]
        F -->|ObjectRef Poll / Write| G
    end

    G -->|IEC 60870-6 / TASE.2| H["Remote Control Center"]
```
*Figure 1: Data flow architecture bridging MongoDB collections and `tase2` code entities.*

Sources: [src/iccp/AGENTS.md:11](https://github.com/riclolsen/json-scada/blob/master/src/iccp/AGENTS.md#L11), [src/iccp/iccp-server/main.go:121-193](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/main.go#L121-L193), [src/iccp/iccp-client/main.go:117-172](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/main.go#L117-L172)

---

## Component Registry and Lifecycle Mapping

```mermaid
graph TD
    subgraph "iccp-server"
        SR["serverRegistry struct"] -->|tracks active| SE["serverEntry struct"]
        SE -->|embeds| PC["protocolConnection struct"]
        SE -->|manages| TS["tase2.Server"]
    end

    subgraph "iccp-client"
        AC["activeClients map"] -->|stores| AMC["activeClient struct"]
        AMC -->|manages| CL["tase2.Client"]
        CR["connRuntime struct"] -->|publishes to| MW["mongoWriter function"]
    end
```
*Figure 2: Code entity relationship mapping for server registries, active clients, and runtimes.*

Sources: [src/iccp/iccp-server/main.go:53-119](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-server/main.go#L53-L119), [src/iccp/iccp-client/main.go:55-88](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/main.go#L55-L88), [src/iccp/iccp-client/main.go:203-207](https://github.com/riclolsen/json-scada/blob/master/src/iccp/iccp-client/main.go#L203-L207)

---
