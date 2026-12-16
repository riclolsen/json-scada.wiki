# Automation Integrations: Node-RED and n8n

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/docs/AGENTS.md)
- [docs/DEVELOPER_GUIDE.md](https://github.com/riclolsen/json-scada/blob/master/docs/DEVELOPER_GUIDE.md)
- [docs/build_windows.md](https://github.com/riclolsen/json-scada/blob/master/docs/build_windows.md)
- [docs/n8n-integration.md](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md)
- [docs/nodered-integration.md](https://github.com/riclolsen/json-scada/blob/master/docs/nodered-integration.md)
- [platform-windows/install_nodered.bat](https://github.com/riclolsen/json-scada/blob/master/platform-windows/install_nodered.bat)
- [sql/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/sql/AGENTS.md)
- [src/node-red-driver/.gitignore](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/.gitignore)
- [src/node-red-driver/PROTOCOL.md](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/PROTOCOL.md)
- [src/node-red-driver/README.md](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md)
- [src/node-red-driver/package-lock.json](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/package-lock.json)
- [src/node-red-driver/package.json](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/package.json)
- [src/node-red-driver/src/app-defs.ts](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/app-defs.ts)
- [src/node-red-driver/src/commands-in.ts](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/commands-in.ts)
- [src/node-red-driver/src/commands-out.ts](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/commands-out.ts)
- [src/node-red-driver/src/ingest.ts](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/ingest.ts)
- [src/node-red-driver/src/load-config.ts](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/load-config.ts)
- [src/node-red-driver/src/log.ts](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/log.ts)
- [src/telegraf-listener/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/telegraf-listener/AGENTS.md)

</details>



## Purpose and Scope

This page documents the technical architecture, implementation, configuration, and workflows for integrating JSON-SCADA with automation and low-code platforms, specifically **Node-RED** and **n8n**. It covers the native `node-red-driver` WebSocket protocol bridge and the `n8n-client` protocol driver alongside their respective ecosystem packages (`node-red-contrib-jsonscada` and `n8n-nodes-jsonscada`).

Sources: [docs/nodered-integration.md:1-16](https://github.com/riclolsen/json-scada/blob/master/docs/nodered-integration.md#L1-L16), [docs/n8n-integration.md:1-12](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L1-L12)

---

## Node-RED Integration Architecture and Driver (`node-red-driver`)

The native **NODE-RED** driver (`src/node-red-driver`) acts as a bridge between JSON-SCADA and Node-RED flows [src/node-red-driver/README.md:1-6](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L1-L6). Instead of relying on an external message broker, it hosts an internal **WebSocket JSON server** to which Node-RED instances connect via the `node-red-contrib-jsonscada` palette [src/node-red-driver/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L3-L5).

### Core Data Paths and Protocol Constants

The driver manages four distinct data paths:
1. **Node-RED → JSON-SCADA (Monitoring):** Flows inject telemetry or status values that are processed and stored in `realtimeData` as standard protocol-sourced tags with built-in alarm detection, historian recording, and Sequence of Events (SOE) handling [src/node-red-driver/README.md:8-10](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L8-L10).
2. **Node-RED → JSON-SCADA (Distribution):** Flows subscribe to live tag updates filtered by tag keys or group scopes (`group1`), receiving an initial snapshot followed by real-time change streams [src/node-red-driver/README.md:11-13](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L11-L13).
3. **Operator → Node-RED (Control):** Operator commands issued in JSON-SCADA on tags owned by a flow are routed into Node-RED [src/node-red-driver/README.md:14-15](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L14-L15).
4. **Node-RED → Field Device (Control):** Flows issue commands against any commandable JSON-SCADA tag, which are staged in `commandsQueue` and dispatched to field protocol drivers [src/node-red-driver/README.md:16-17](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L16-L17).

The runtime defaults and timing profiles are defined in `AppDefs` [src/node-red-driver/src/app-defs.ts:18-58](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/app-defs.ts#L18-L58):
- Default WebSocket port: `51931` (`DEFAULT_BIND_PORT`) [src/node-red-driver/src/app-defs.ts:30](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/app-defs.ts#L30)
- Ingest bulk cycle period: `500` ms (`INGEST_CYCLE_MS`) [src/node-red-driver/src/app-defs.ts:37](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/app-defs.ts#L37)
- Outbound change stream flush batching: `200` ms (`PUBLISH_FLUSH_MS`) [src/node-red-driver/src/app-defs.ts:39](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/app-defs.ts#L39)
- Maximum per-client queue capacity: `10000` (`MAX_CLIENT_QUEUE`) [src/node-red-driver/src/app-defs.ts:44](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/app-defs.ts#L44)

```mermaid
graph TD
    subgraph "Node-RED Runtime"
        N1["node-red-contrib-jsonscada Palette"]
    end
    subgraph "json-scada NODE-RED Driver"
        WS["WebSocket JSON Server src/node-red-driver"]
        ING["Ingest Service ingest.ts"]
        PUB["Publisher Service"]
    end
    subgraph "MongoDB Storage"
        RT["realtimeData Collection"]
        CQ["commandsQueue Collection"]
    end

    N1 -- "WS JSON /hello /subscribe /inject" --> WS
    WS --> ING
    ING --> RT
    RT -- "Change Streams" --> PUB
    PUB -- "Live Tag Updates" --> N1
    N1 -- "Commands" --> WS
    WS --> CQ
```
*Figure 1: Node-RED Driver Data Flow Architecture*

Sources: [src/node-red-driver/README.md:1-22](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L1-L22), [src/node-red-driver/src/app-defs.ts:18-58](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/src/app-defs.ts#L18-L58)

### Driver Configuration and Deployment

To configure the `NODE-RED` driver instance and its connection within MongoDB:

1. Create a document in `protocolDriverInstances`:
```js
db.protocolDriverInstances.insertOne({
  protocolDriver: "NODE-RED",
  protocolDriverInstanceNumber: 1,
  enabled: true,
  logLevel: 1,
  nodeNames: ["mainNode"]
})
```
[src/node-red-driver/README.md:39-47](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L39-L47)

2. Create a corresponding document in `protocolConnections`:
```js
db.protocolConnections.insertOne({
  protocolDriver: "NODE-RED",
  protocolDriverInstanceNumber: 1,
  protocolConnectionNumber: 9100,
  name: "NODERED1",
  enabled: true,
  commandsEnabled: true,
  autoCreateTags: true,
  ipAddressLocalBind: "0.0.0.0:51931",
  ipAddresses: ["127.0.0.1"],
  topics: [],
  password: ""
})
```
[src/node-red-driver/README.md:65-80](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L65-L80)

The driver runs as a background service managed via **WinSW** on Windows (`JSON_SCADA_nodered_driver`) or **Supervisor** on Linux (`nodered_driver`) [docs/nodered-integration.md:57-61](https://github.com/riclolsen/json-scada/blob/master/docs/nodered-integration.md#L57-L61).

Sources: [src/node-red-driver/README.md:34-80](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L34-L80), [docs/nodered-integration.md:57-61](https://github.com/riclolsen/json-scada/blob/master/docs/nodered-integration.md#L57-L61)

---

## n8n Integration Architecture and Protocol Driver (`n8n-client`)

The bidirectional **N8N** integration links JSON-SCADA with the n8n automation platform using an internal protocol driver (`src/n8n-client`) and community action/trigger nodes (`n8n-nodes-jsonscada`) [docs/n8n-integration.md:1-12](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L1-L12).

### Inbound and Outbound Workflows

The system supports two main operational directions:
1. **SCADA → n8n:** The `n8n-client` driver listens to MongoDB change streams on `realtimeData` and `soeData`, batching value modifications, alarms, integrity snapshots, and heartbeats into HTTP POST payloads sent to n8n webhook URLs (`endpointURLs`) [docs/n8n-integration.md:15-29](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L15-L29).
2. **n8n → SCADA:** Workflows push values directly to the driver's HTTP listener (default port `51930`), or communicate supervisory actions (reads, browsing, command execution, and alarm/event acknowledgments) via the `server_realtime_auth` REST API using JWT authentication and RBAC enforcement [docs/n8n-integration.md:15-33](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L15-L33).

```mermaid
graph TD
    subgraph "n8n Platform"
        TRIG["JSON-SCADA Trigger Node"]
        ACT["JSON-SCADA Action Node"]
    end
    subgraph "json-scada Backend"
        N8NC["N8N Protocol Driver src/n8n-client"]
        SRA["server_realtime_auth /Invoke"]
        DB["MongoDB realtimeData / soeData"]
    end

    DB -- "Change Streams" --> N8NC
    N8NC -- "HTTP POST Webhook Batches" --> TRIG
    ACT -- "REST API /Invoke (JWT, RBAC)" --> SRA
    ACT -- "HTTP POST Values" --> N8NC
```
*Figure 2: n8n Integration Architecture*

Sources: [docs/n8n-integration.md:10-34](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L10-L34)

### Configuring the N8N Connection

Connection parameters for the n8n driver in AdminUI include:
- **N8N Webhook URLs** (`endpointURLs`): Target production webhook URLs for the n8n workflow trigger nodes [docs/n8n-integration.md:38-40](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L38-L40).
- **Outbound Bearer Token** (`passphrase`): Optional token injected into the `Authorization: Bearer` header of webhook dispatches [docs/n8n-integration.md:41-42](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L41-L42).
- **Bind Address** (`ipAddressLocalBind`): Inbound HTTP listener binding (defaults to `0.0.0.0:51930`) [docs/n8n-integration.md:43](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L43).
- **Authentication**: Basic-auth username and password configuration for inbound calls. Leaving the username blank rejects all unauthenticated data pushes or command requests [docs/n8n-integration.md:44-45](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L44-L45).

Sources: [docs/n8n-integration.md:35-51](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L35-L51)

---

## Security, Redundancy, and Production Considerations

When deploying automation bridge integrations in production environments, operators must observe specific security and high-availability protocols:

- **Network Binding:** For local co-located automation runtimes, bind protocol listeners exclusively to loopback addresses (`127.0.0.1:51931` for Node-RED or `127.0.0.1:51930` for n8n) [src/node-red-driver/README.md:116](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L116), [docs/n8n-integration.md:43](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L43).
- **Authentication Secrets:** Enforce secure shared access secrets (`password` tokens in connection configurations and webhook bearer tokens) [src/node-red-driver/README.md:93](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L93), [docs/n8n-integration.md:41-42](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L41-L42).
- **Transport Security:** Enable TLS (`wss://` for WebSockets) via certificate configuration parameters (`localCertFilePath`, `privateKeyFilePath`, `rootCertFilePath`) for any off-host link [src/node-red-driver/README.md:96-98](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L96-L98).
- **Command Gating:** Explicitly manage the `commandsEnabled` flag. Set to `false` unless automation workflows explicitly require command actuation capabilities [src/node-red-driver/README.md:86](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L86), [docs/nodered-integration.md:105](https://github.com/riclolsen/json-scada/blob/master/docs/nodered-integration.md#L105).
- **Active/Standby Redundancy:** Both drivers integrate with the platform redundancy framework. Only the active node (indicated by `activeNodeName` in `protocolDriverInstances`) binds listener ports and processes live payloads, while standby instances monitor keep-alive timestamps (`activeNodeKeepAliveTimeTag`) to perform automatic failover [src/node-red-driver/README.md:39-59](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L39-L59).

Sources: [src/node-red-driver/README.md:34-120](https://github.com/riclolsen/json-scada/blob/master/src/node-red-driver/README.md#L34-L120), [docs/nodered-integration.md:100-112](https://github.com/riclolsen/json-scada/blob/master/docs/nodered-integration.md#L100-L112), [docs/n8n-integration.md:35-45](https://github.com/riclolsen/json-scada/blob/master/docs/n8n-integration.md#L35-L45)

---
