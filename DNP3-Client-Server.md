# DNP3 Client/Server

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/dnp3-go/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md)
- [src/dnp3-go/README.md](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md)
- [src/dnp3-go/cmd/dnp3client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3client/README.md)
- [src/dnp3-go/cmd/dnp3loadgen/main.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3loadgen/main.go)
- [src/dnp3-go/cmd/dnp3server/README.md](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3server/README.md)
- [src/dnp3-go/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/go.mod)
- [src/dnp3-go/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/go.sum)
- [src/dnp3-go/internal/clientapp/autocreate.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/autocreate.go)
- [src/dnp3-go/internal/clientapp/commandindex_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/commandindex_test.go)
- [src/dnp3-go/internal/clientapp/commands.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/commands.go)
- [src/dnp3-go/internal/clientapp/engine.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/engine.go)
- [src/dnp3-go/internal/clientapp/handler.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/handler.go)
- [src/dnp3-go/internal/clientapp/loopback_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/loopback_test.go)
- [src/dnp3-go/internal/clientapp/model.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go)
- [src/dnp3-go/internal/clientapp/mongoupdate.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/mongoupdate.go)
- [src/dnp3-go/internal/clientapp/queue_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/queue_test.go)
- [src/dnp3-go/internal/clientapp/reconnect_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/reconnect_test.go)
- [src/dnp3-go/internal/clientapp/review_fixes_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/review_fixes_test.go)
- [src/dnp3-go/internal/clientapp/scans.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/scans.go)
- [src/dnp3-go/internal/dnp3util/bus.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/dnp3util/bus.go)
- [src/dnp3-go/internal/dnp3util/channelspec.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/dnp3util/channelspec.go)
- [src/dnp3-go/internal/dnp3util/countchan.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/dnp3util/countchan.go)
- [src/dnp3-go/internal/dnp3util/countchan_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/dnp3util/countchan_test.go)
- [src/dnp3-go/internal/serverapp/autocreate.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/autocreate.go)
- [src/dnp3-go/internal/serverapp/commands.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/commands.go)
- [src/dnp3-go/internal/serverapp/model.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/model.go)
- [src/dnp3-go/internal/serverapp/outputs_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/outputs_test.go)
- [src/dnp3-go/internal/serverapp/outstation.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/outstation.go)
- [src/dnp3-go/internal/serverapp/review_fixes_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/review_fixes_test.go)
- [src/dnp3-go/internal/serverapp/variations_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/variations_test.go)
- [src/go-common/jsredundancy/jsredundancy.go](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go)
- [src/go.work](https://github.com/riclolsen/json-scada/blob/master/src/go.work)
- [src/go.work.sum](https://github.com/riclolsen/json-scada/blob/master/src/go.work.sum)

</details>



## Purpose and Scope
The DNP3 (Distributed Network Protocol) driver suite in JSON-SCADA provides industrial-grade support for power system automation, SCADA, and IIoT applications [src/dnp3-go/AGENTS.md:1-8](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L1-L8). It encompasses both client (master) and server (outstation) roles implemented as high-performance, pure-Go drop-in alternative drivers (`dnp3-client` and `dnp3-server`) located in `src/dnp3-go`, replacing legacy C++ implementations without requiring external native dependencies like `opendnp3`, `mongo-cxx-driver`, or CMake [src/dnp3-go/AGENTS.md:1-8](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L1-L8), [src/dnp3-go/README.md:1-12](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L1-L12).

Both drivers interact directly with MongoDB collections (`protocolDriverInstances`, `protocolConnections`, `realtimeData`, and `commandsQueue`) for configuration, telemetry ingestion, and bidirectional command dispatch [src/dnp3-go/README.md:13-16](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L13-L16), [src/dnp3-go/cmd/dnp3server/README.md:112-120](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3server/README.md#L112-L120).

Sources: [src/dnp3-go/AGENTS.md:1-8](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L1-L8), [src/dnp3-go/README.md:1-16](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L1-L16), [src/dnp3-go/cmd/dnp3server/README.md:112-120](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3server/README.md#L112-L120)

---

## DNP3 Client (Master)
The DNP3 Master driver (`dnp3-client`, `DNP3`) manages outbound connections to remote outstations (RTUs, IEDs, gateways), executing periodic polling, class scans, time synchronization, and command dispatches [src/dnp3-go/README.md:1-12](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L1-L12), [src/dnp3-go/cmd/dnp3client/README.md:3-7](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3client/README.md#L3-L7).

### Polling, Scanning, and Command Workflow
* **Class Scans**: Managed via `classScanLoop` and periodic scheduling, executing integrity polls and Class 1, 2, and 3 event scans using configured timing parameters [src/dnp3-go/cmd/dnp3client/README.md:100-115](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3client/README.md#L100-L115).
* **Range Scans**: Periodic polling of explicit point ranges using `session.ScanRange` [src/dnp3-go/internal/clientapp/model.go:61-68](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L61-L68).
* **Time Synchronization**: Handled by periodic tasks writing the outstation clock upon connection [src/dnp3-go/README.md:84-86](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L84-L86).
* **Command Dispatch**: Commands originating from the HMI or automation scripts are placed in MongoDB's `commandsQueue`. The `commandsLoop` method watches this queue via MongoDB change streams, invokes `executeCommand` to validate parameters and expiration (`CommandExpiry`), maps group/variation types (such as CROB `dnp3util.GroupCROBCommand` or Analog Output Blocks `dnp3util.GroupAnalogOutputBlock`), and executes them via `session.SelectAndOperate` or `session.DirectOperate` [src/dnp3-go/internal/clientapp/commands.go:48-194](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/commands.go#L48-L194).

Title: "Client Code Entity Architecture and Data Flow"
```mermaid
graph TD
    subgraph "MongoDB Storage"
        CQ["ProtocolCommandsQueue"]
        RD["RealtimeDataCollection"]
    end

    subgraph "clientapp Package"
        ENG["Engine"]
        CMDW["commandsLoop"]
        EXC["executeCommand"]
        SESS["master.Session"]
    end

    subgraph "Remote Outstation"
        OUT["OutstationDevice"]
    end

    CQ -- "ChangeStream" --> CMDW
    CMDW -- "Dispatches" --> EXC
    EXC -- "DirectOrSelectAndOperate" --> SESS
    SESS -- "DNP3Command" --> OUT

    OUT -- "UnsolicitedOrPolledData" --> SESS
    SESS -- "HandleData" --> RD

    ENG --> CMDW
```
Sources: [src/dnp3-go/internal/clientapp/commands.go:48-194](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/commands.go#L48-L194), [src/dnp3-go/internal/clientapp/engine.go:82-162](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/engine.go#L82-L162)

---

## DNP3 Server (Outstation)
The DNP3 Server (`dnp3-server`, `DNP3_SERVER`) publishes supervised JSON-SCADA tags from MongoDB (`realtimeData`) to external DNP3 master control centers as binary, analog, and counter points [src/dnp3-go/cmd/dnp3server/README.md:1-10](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3server/README.md#L1-L10).

### Database Sizing, Point Configuration, and Command Handling
* **Database Sizing**: At startup, the server queries supervised tags, calculates the maximum object address per point family, and provisions an internal outstation database (`outstation.DatabaseConfig`) [src/dnp3-go/cmd/dnp3server/README.md:92-104](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3server/README.md#L92-L104).
* **Point Configuration**: Applies family-wide default static variations, event variations, and event classes, followed by per-point overrides from tag destination records [src/dnp3-go/cmd/dnp3server/README.md:92-104](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3server/README.md#L92-L104).
* **Command Processing**: The `commandHandler` implementation answers control function codes (`HasOutput`, `SelectCROB`, `OperateCROB`), verifies point mapping, and queues resulting actions back into JSON-SCADA's `commandsQueue` while logging security events via `dnp3sec` [src/dnp3-go/internal/serverapp/commands.go:45-132](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/commands.go#L45-L132).
* **Statistics & Keep-Alive**: Periodically updates the `protocolDriverInstances` and `protocolConnections` collections with connection state, traffic counters, link frame CRC errors, and event queue metrics [src/dnp3-go/cmd/dnp3server/README.md:112-120](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3server/README.md#L112-L120).

Title: "Server Code Entity Architecture and Data Flow"
```mermaid
graph TD
    subgraph "MongoDB Storage"
        RD["RealtimeDataCollection"]
        CQ["CommandsQueueCollection"]
        INST["ProtocolDriverInstancesCollection"]
    end

    subgraph "serverapp Package"
        SRV["Engine"]
        STN["outstation.Outstation"]
        CMD["commandHandler"]
    end

    subgraph "External Master"
        MST["MasterController"]
    end

    RD -- "ChangeStream" --> SRV
    SRV -- "UpdateDatabase" --> STN

    MST -- "DNP3ControlRequest" --> STN
    STN -- "HandleCommand" --> CMD
    CMD -- "QueueCommand" --> CQ
```
Sources: [src/dnp3-go/cmd/dnp3server/README.md:92-120](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3server/README.md#L92-L120), [src/dnp3-go/internal/serverapp/commands.go:45-132](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/commands.go#L45-L132)

---

## Go DNP3 Drivers Architecture
The pure-Go driver suite (`src/dnp3-go`) is structured around modular packages built on top of `github.com/dscsystems/go-dnp3` [src/dnp3-go/AGENTS.md:1-19](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L1-L19):
* `cmd/dnp3client` & `cmd/dnp3server`: Application entry points, CLI parsing, and configuration loading [src/dnp3-go/AGENTS.md:81-82](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L81-L82)
* `internal/dnp3util`: Protocol utilities, group tables, quality mapping, CROB translation, and `multidrop.Bus` integration [src/dnp3-go/AGENTS.md:86-87](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L86-L87)
* `internal/clientapp`: Master driver engine implementation [src/dnp3-go/AGENTS.md:91](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L91)
* `internal/serverapp`: Outstation driver engine implementation [src/dnp3-go/AGENTS.md:92](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L92)
* `internal/dnp3sec`: Security events (`secEvents`) and peer identification (`stats.peerIdentity`) [src/dnp3-go/AGENTS.md:88-90](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L88-L90)

Sources: [src/dnp3-go/AGENTS.md:1-93](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md#L1-L93)

---

## TLS Security and Transport Modes
Both client and server drivers support flexible channel transports configured via channel specifications (`dnp3util`) and `ChannelSpec` [src/dnp3-go/internal/clientapp/model.go:177-192](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L177-L192):
* **TCP Active / TCP Passive**: Direct socket connection or listener [src/dnp3-go/README.md:17](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L17)
* **TLS Active / TLS Passive**: Mutual-authentication TLS wrappers enforcing a TLS 1.2+ security floor (`dnp3util.ChannelSpec`) [src/dnp3-go/README.md:87-88](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L87-L88), [src/dnp3-go/internal/clientapp/model.go:190-192](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L190-L192)
* **Serial**: Direct RS-232/RS-485 serial communications with configurable baud rate, parity, and stop bits [src/dnp3-go/internal/clientapp/model.go:180-188](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L180-L188)
* **UDP**: Datagram-based transport handling application fragments [src/dnp3-go/README.md:52-54](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L52-L54)

Sources: [src/dnp3-go/README.md:17-88](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md#L17-L88), [src/dnp3-go/internal/clientapp/model.go:177-192](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L177-L192)

---

## Address Mapping and Configuration Reference
Protocol connections map JSON-SCADA tags to DNP3 object addresses across standard DNP3 point families:

| Parameter / Field | Type | Description |
| :--- | :--- | :--- |
| `ipAddresses` | Array | Remote endpoint IP:Port strings for active connection modes [src/dnp3-go/internal/clientapp/model.go:79](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L79) |
| `ipAddressLocalBind` | String | Local bind address for passive or UDP server sockets [src/dnp3-go/internal/clientapp/model.go:78](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L78) |
| `localLinkAddress` | Integer | Local DNP3 data link address [src/dnp3-go/internal/clientapp/model.go:94](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L94) |
| `remoteLinkAddress` | Integer | Remote DNP3 data link address [src/dnp3-go/internal/clientapp/model.go:95](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L95) |
| `connectionMode` | String | Transport mode (`TCP ACTIVE`, `TCP PASSIVE`, `TLS ACTIVE`, `TLS PASSIVE`, `SERIAL`, `UDP`) [src/dnp3-go/internal/clientapp/model.go:77](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L77) |
| `giInterval` | Integer | General Interrogation (GI) poll interval in seconds [src/dnp3-go/internal/clientapp/model.go:96](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L96) |
| `class0ScanInterval` | Integer | Class 0 static data scan interval in seconds [src/dnp3-go/internal/clientapp/model.go:97](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L97) |
| `enableUnsolicited` | Boolean | Enables or disables unsolicited message generation/handling [src/dnp3-go/internal/clientapp/model.go:103](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L103) |

Sources: [src/dnp3-go/internal/clientapp/model.go:69-111](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/model.go#L69-L111), [src/dnp3-go/cmd/dnp3client/README.md:130-152](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3client/README.md#L130-L152)

---
