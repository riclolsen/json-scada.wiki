# Shared Go Libraries (go-common)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/check-links.mjs](https://github.com/riclolsen/json-scada/blob/master/docs/check-links.mjs)
- [docs/report_generators.md](https://github.com/riclolsen/json-scada/blob/master/docs/report_generators.md)
- [docs/sync-index.mjs](https://github.com/riclolsen/json-scada/blob/master/docs/sync-index.mjs)
- [src/dnp3-go/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/AGENTS.md)
- [src/dnp3-go/README.md](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/README.md)
- [src/dnp3-go/cmd/dnp3loadgen/main.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/cmd/dnp3loadgen/main.go)
- [src/dnp3-go/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/go.mod)
- [src/dnp3-go/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/go.sum)
- [src/dnp3-go/internal/clientapp/loopback_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/loopback_test.go)
- [src/dnp3-go/internal/clientapp/queue_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/clientapp/queue_test.go)
- [src/dnp3-go/internal/serverapp/outputs_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/outputs_test.go)
- [src/dnp3-go/internal/serverapp/outstation.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/outstation.go)
- [src/dnp3-go/internal/serverapp/variations_test.go](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/internal/serverapp/variations_test.go)
- [src/go-common/README.md](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md)
- [src/go-common/jsredundancy/jsredundancy.go](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go)
- [src/go.work](https://github.com/riclolsen/json-scada/blob/master/src/go.work)
- [src/go.work.sum](https://github.com/riclolsen/json-scada/blob/master/src/go.work.sum)
- [src/opcdaaehda-client-solution-net/README.md](https://github.com/riclolsen/json-scada/blob/master/src/opcdaaehda-client-solution-net/README.md)

</details>



The `go-common` module (`github.com/riclolsen/json-scada/src/go-common`) provides the foundational, reusable Go packages shared across all JSON-SCADA protocol drivers and background services (such as `dnp3-go`, `OPC-UA-Client-Go`, `iec60870-5`, and `modbus-go`) [src/go-common/README.md:1-8](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L1-L8). Its primary objective is to centralize common SCADA boilerplate—including configuration loading, logging, MongoDB connection management, redundancy arbitration, realtime data queueing, command processing, and security event auditing—while ensuring absolute behavioural compatibility with the original C# and C++ implementations [src/go-common/README.md:11-15](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L11-L15).

---

## Architecture and Package Overview

The library encapsulates common infrastructure tasks into decoupled, focused packages. Drivers import these packages via a local module replacement or workspace configuration [src/dnp3-go/go.mod:24](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/go.mod#L24), [src/go.work:8](https://github.com/riclolsen/json-scada/blob/master/src/go.work#L8).

```mermaid
graph TD
    subgraph ProtocolDriver ["Protocol Driver (e.g., dnp3-go / modbus-go)"]
        A["cmd/main.go"] --> B["internal/clientapp"]
    end

    subgraph GoCommon ["github.com/riclolsen/json-scada/src/go-common"]
        C["jsconfig"] -->|Load Config & CLI| A
        D["jslog"] -->|Levelled Logging| A
        E["jsmongo"] -->|BSON / Connection| B
        F["jsredundancy"] -->|Active/Standby Arbitrator| B
        G["jsrtdata"] -->|Realtime Data Queue| B
        H["jscommands"] -->|Commands Queue Pipeline| B
        I["jstags"] -->|Auto-Create Tag Defaults| B
        J["jstls"] -->|IEC 62351-3 TLS Plumbing| B
        K["jssecevents"] -->|Security Auditing| B
        L["jsstats"] -->|protocolConnections Stamping| B
    end

    ProtocolDriver --> GoCommon

    classDef default fill:none,stroke:#000,stroke-width:2px;
```
*Sources: [src/go-common/README.md:31-46](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L31-L46), [src/dnp3-go/go.mod:1-24](https://github.com/riclolsen/json-scada/blob/master/src/dnp3-go/go.mod#L1-L24) *

---

## Core Packages Breakdown

### 1. Configuration and Logging (`jsconfig`, `jslog`)
* **`jsconfig`**: Manages parsing of `conf/json-scada.json`, environment resolution, path defaults, and standardized command-line arguments (`<instanceNumber> <logLevel> <configFile>`) [src/go-common/README.md:35](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L35).
* **`jslog`**: Implements a leveled logger with buffered stdout writing and a `slog` bridge for underlying protocol libraries [src/go-common/README.md:36](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L36). All loggers enforce a unified timestamp format (`jslog.TimeFormat`), corresponding to C#'s "o" round-trip layout with full fractional seconds and local UTC offsets [src/go-common/README.md:51-56](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L51-L56):
  ```text
  [2026-03-04T05:06:07.0800000-03:00] message
  ```

Sources: [src/go-common/README.md:35-36](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L35-L36), [src/go-common/README.md:51-56](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L51-L56)

### 2. Database and Data Models (`jsmongo`, `jsmodel`, `jstags`, `jsrtdata`)
* **`jsmongo`**: Handles MongoDB client instantiation, ping loops, standard collection naming constants (`RealtimeDataCollectionName`, etc.), and permissive BSON accessors [src/go-common/README.md:37](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L37).
* **`jsmodel`**: Validates the `protocolDriverInstances` document and executes node-membership checks [src/go-common/README.md:38](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L38).
* **`jstags`**: Provides default field structures for auto-created tags and manages `_id` partitioning per protocol connection [src/go-common/README.md:43](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L43). `jstags.BaseDoc()` populates base tag attributes while leaving protocol-specific deviations (such as deadbands or specific invalidation timeouts) to the individual drivers [src/go-common/README.md:76-78](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L76-L78).
* **`jsrtdata`**: Implements the acquired-value buffer queue and constructs the `SourceDataUpdate` document (`jsrtdata.SourceDataUpdate`) [src/go-common/README.md:41](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L41). Because protocol drivers differ on optional metadata fields, `SourceDataUpdate` exposes 12 typed baseline fields alongside an extensible `Extra` map for driver-specific properties [src/go-common/README.md:71-75](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L71-L75).

Sources: [src/go-common/README.md:37-38](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L37-L38), [src/go-common/README.md:41](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L41), [src/go-common/README.md:43](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L43), [src/go-common/README.md:71-78](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L71-L78)

### 3. Command Processing and Redundancy (`jscommands`, `jsredundancy`)
* **`jscommands`**: Manages the `commandsQueue` polling pipeline, field extractions, timeout checks, and asynchronous acknowledgment or cancellation writebacks [src/go-common/README.md:42](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L42).
* **`jsredundancy`**: Arbitrates active/standby state machines using an **unchanged-count** takeover algorithm [src/go-common/README.md:44](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L44).

```mermaid
sequenceDiagram
    participant StandbyDriver as "jsredundancy.Monitor"
    participant KeepAliveTag as "activeNodeKeepAliveTimeTag"
    participant ActiveDriver as "Active Node"

    loop Every 5 Seconds
        StandbyDriver->>KeepAliveTag: Read timestamp value
        alt Value advances
            KeepAliveTag-->>StandbyDriver: New timestamp
            StandbyDriver->>StandbyDriver: Reset unchanged counter (=0)
        else Value remains identical
            KeepAliveTag-->>StandbyDriver: Stale timestamp
            StandbyDriver->>StandbyDriver: Increment unchanged counter
            alt Counter > 4 (Stalled > 20s)
                StandbyDriver->>StandbyDriver: Trigger Takeover() -> Become Active
            end
        end
    end
```
*Sources: [src/go-common/README.md:94-100](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L94-L100), [src/go-common/README.md:124-125](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L124-L125) *

Sources: [src/go-common/README.md:42](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L42), [src/go-common/README.md:44](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L44), [src/go-common/README.md:94-125](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L94-L125)

### 4. Security, Statistics and Transport (`jstls`, `jssecevents`, `jsstats`)
* **`jstls`**: Encapsulates certificate verification, TLS version floors (IEC 62351-3 compliance), and cipher suite selections [src/go-common/README.md:39](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L39).
* **`jssecevents`**: Manages the `secEvents` auditing collection via a non-blocking batched writer (`Writer.Emit` / `Run`), performing MAC address enrichment, rate limiting, and throttling (`Throttle`: enforces maximum event frequency per key) [src/go-common/README.md:45](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L45).
* **`jsstats`**: Formats and flushes metrics to the `protocolConnections` collection, updating fields like `stats.isConnected` via `jsstats.Bool` [src/go-common/README.md:40](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L40).

Sources: [src/go-common/README.md:39-40](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L39-L40), [src/go-common/README.md:45](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L45)

---

## Data Flow in Driver Integration

The sequence below illustrates how a protocol driver utilizes `go-common` libraries during startup, acquisition cycles, command dispatch, and redundancy arbitration.

```mermaid
graph TD
    Start([Driver Process Start]) --> Config["jsconfig.LoadConfig()"]
    Config --> Log["jslog.InitLogger()"]
    Log --> Mongo["jsmongo.Connect()"]
    Mongo --> Redundancy["jsredundancy.NewMonitor()"]

    Redundancy --> CheckRole{Is Active?}
    CheckRole -- No --> StandbyLoop["Poll Keep-Alive Tag / Wait"]
    StandbyLoop --> CheckRole

    CheckRole -- Yes --> ActiveLoop[Protocol Connection Active]

    ActiveLoop --> Acq[Receive Telemetry from Device]
    Acq --> RTQueue["jsrtdata.ValueQueue.Push()"]
    RTQueue --> BatchWrite["jsmongo.BulkWriteRealtimeData()"]

    ActiveLoop --> CmdCheck["jscommands.PollQueue()"]
    CmdCheck --> CmdExec[Execute Control on Device]
    CmdExec --> CmdAck["jscommands.AcknowledgeCommand()"]

    ActiveLoop --> Stats["jsstats.Writer.Publish()"]

    classDef default fill:none,stroke:#000,stroke-width:2px;
```
*Sources: [src/go-common/README.md:31-46](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L31-L46), [src/go-common/README.md:71-125](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L71-L125) *

Sources: [src/go-common/README.md:31-46](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L31-L46), [src/go-common/README.md:71-125](https://github.com/riclolsen/json-scada/blob/master/src/go-common/README.md#L71-L125)

---
