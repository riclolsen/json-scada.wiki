# IEC 61850 Client and Server

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/iec61850/iec61850_client/.gitignore](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/.gitignore)
- [src/iec61850/iec61850_client/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md)
- [src/iec61850/iec61850_client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md)
- [src/iec61850/iec61850_client/config.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/config.go)
- [src/iec61850/iec61850_client/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go)
- [src/iec61850/iec61850_client/discovery.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/discovery.go)
- [src/iec61850/iec61850_client/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/go.mod)
- [src/iec61850/iec61850_client/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/go.sum)
- [src/iec61850/iec61850_client/loopback_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/loopback_test.go)
- [src/iec61850/iec61850_client/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/main.go)
- [src/iec61850/iec61850_client/mongo_update.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/mongo_update.go)
- [src/iec61850/iec61850_client/rcb_claim.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/rcb_claim.go)
- [src/iec61850/iec61850_client/rcb_claim_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/rcb_claim_test.go)
- [src/iec61850/iec61850_client/report_handler.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/report_handler.go)
- [src/iec61850/iec61850_client/reports.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports.go)
- [src/iec61850/iec61850_client/reports_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports_test.go)
- [src/iec61850/iec61850_client/tags_creation.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/tags_creation.go)
- [src/iec61850/iec61850_client/tags_creation_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/tags_creation_test.go)
- [src/iec61850/iec61850_client/testdata/tagdoc.golden](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/testdata/tagdoc.golden)
- [src/iec61850/iec61850_server/.gitignore](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/.gitignore)
- [src/iec61850/iec61850_server/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md)
- [src/iec61850/iec61850_server/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/README.md)
- [src/iec61850/iec61850_server/cdc.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/cdc.go)
- [src/iec61850/iec61850_server/config.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/config.go)
- [src/iec61850/iec61850_server/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/go.mod)
- [src/iec61850/iec61850_server/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/go.sum)
- [src/iec61850/iec61850_server/selftest.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/selftest.go)
- [src/iec61850/iec61850_server/server.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/server.go)
- [src/mcp-json-scada-db/src/driver-configuration-skills.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/driver-configuration-skills.ts)

</details>



## Purpose and Scope

This document provides detailed technical documentation for the pure-Go IEC 61850 Manufacturing Message Specification (MMS) client and server (gateway) drivers within JSON-SCADA. These components replace legacy C# implementations, running natively on Go 1.26 without external native libraries (such as libiec61850 C bindings) by leveraging the `github.com/dscsystems/go-iec61850` protocol stack [src/iec61850/iec61850_client/AGENTS.md:1-19](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L1-L19), [src/iec61850/iec61850_server/AGENTS.md:1-19](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L1-L19).

The scope covers client-side ACSI device discovery, Report Control Block (RCB) claiming mechanics, automated tag generation, report ingestion, as well as server-side model building from MongoDB `realtimeData`, change-stream synchronization, and command execution pipelines.

---

## IEC 61850 MMS Client Architecture and Operation

The IEC 61850 client driver (`iec61850_client`) maintains connections to multiple Intelligent Electronic Devices (IEDs), negotiates MMS associations, discovers data models, subscribes to reports, and falls back to polling un-reported points.

### Connection Management and State Machine

Each connection is governed by a state machine running inside `connectionLoop` (`connection.go`), which coordinates dialing, association keep-alives, and active/standby redundancy arbitration via `redundancy.Active()` [src/iec61850/iec61850_client/connection.go:40-65](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go#L40-L65).

```mermaid
graph TD
    subgraph "Connection Lifecycle [src/iec61850/iec61850_client/connection.go]"
        A["connectionLoop"] --> B{"redundancy.Active()?"}
        B -- "Yes" --> C["runConnection"]
        B -- "No" --> D["time.Sleep(1s)"] --> A
        C --> E["client.Dial"]
        E --> F["MMS Identify"]
        F --> G["discoverServer"]
        G --> H["pollLoop"]
        H --> I{"Connection Error or Inactive?"}
        I -- "Yes" --> J["closeConnection"] --> A
    end
```
*Sources: [src/iec61850/iec61850_client/connection.go:40-160](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go#L40-L160)*

Upon successful TCP dial (`client.Dial`), the driver optionally executes an MMS `Identify` request to retrieve vendor details, model names, and revisions if `PeerIdentification` is enabled [src/iec61850/iec61850_client/connection.go:107-137](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go#L107-L137).

### ACSI Discovery and Data Set Parsing

The discovery engine (`discovery.go`) browses the remote IED using Abstract Communication Service Interface (ACSI) primitives to discover Logical Devices (LDs), Logical Nodes (LNs), Data Sets, and Report Control Blocks (both buffered `BRCB` and unbuffered `URCB`) [src/iec61850/iec61850_client/AGENTS.md:26](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L26).

When `autoCreateTags` is configured true, discovered points are automatically registered and published to MongoDB [src/iec61850/iec61850_client/AGENTS.md:26](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L26), [src/iec61850/iec61850_client/README.md:75](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L75). Attributes are ordered according to the type description (`GetVariableAccessAttributes`) rather than alphabetical MMS lists to ensure structural elements like quality (`q`) and timestamps (`t`) align correctly [src/iec61850/iec61850_client/AGENTS.md:71-74](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L71-L74).

### Report Control Block (RCB) Claiming and Activation

Report activation is handled in `reports.go` and `rcb_claim.go`. Before enabling an RCB, the driver assesses its occupancy state (`readRCBOccupancy`) to determine ownership, active reservations (`ResvTms`), and whether another client holds the block [src/iec61850/iec61850_client/reports.go:108-143](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports.go#L108-L143), [src/iec61850/iec61850_client/rcb_claim_test.go:99-147](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/rcb_claim_test.go#L99-L147).

```mermaid
graph TD
    subgraph "RCB Claim Engine [src/iec61850/iec61850_client/rcb_claim.go]"
        RC["enableRCB"] --> OCC["readRCBOccupancy"]
        OCC --> CLM["claimRCB"]
        CLM --> CHK{"claim.use?"}
        CHK -- "No" --> RET["markRCBRetry"]
        CHK -- "Yes" --> SUB["client.EnableReporting"]
    end
```
*Sources: [src/iec61850/iec61850_client/reports.go:108-143](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports.go#L108-L143), [src/iec61850/iec61850_client/rcb_claim.go:1-50](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/rcb_claim.go#L1-L50)*

To prevent silent hijacking of blocks belonging to another active SCADA gateway (Edition 1 and Edition 2 rules), the driver evaluates the `Owner` field against its local IP (`routeLocalIP`) [src/iec61850/iec61850_client/reports.go:120-136](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports.go#L120-L136). If reserved for this host or idle, it writes reservation time (`ResvTms`) and binds subscriptions [src/iec61850/iec61850_client/reports.go:144-162](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports.go#L144-L162), [src/iec61850/iec61850_client/rcb_claim_test.go:99-125](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/rcb_claim_test.go#L99-L125).

### Report Handling and Value Extraction

Incoming reports are processed asynchronously via callbacks executing on the association's reader goroutine (`report_handler.go`) [src/iec61850/iec61850_client/AGENTS.md:63](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L63). Values, validity quality flags (`q`), and UTC timestamps (`t`) are extracted from structured MMS values [src/iec61850/iec61850_client/AGENTS.md:60](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L60). Composite objects (such as `WYE`, `DEL`, or `SEQ`) are split into individual phase elements (`Parts`), and all numerical values are normalized to Go `float64` to ensure correct BSON double encoding [src/iec61850/iec61850_client/AGENTS.md:61-62](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L61-L62).

### Automatic Tag Generation

When `autoCreateTags` is enabled, `tags_creation.go` dynamically constructs point documents in MongoDB [src/iec61850/iec61850_client/AGENTS.md:33,51-54](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L33).
* The generated `tag` identifier follows the syntax: `<connection>;<object reference>[<FC>]` (e.g., `IED1;LD1/GGIO1.Ind1.stVal[ST]`) [src/iec61850/iec61850_client/AGENTS.md:51-54](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L51-L54).
* Hierarchical grouping fields (`group1`, `group2`, `group3`) are derived by parsing logical device and node splits [src/iec61850/iec61850_client/AGENTS.md:51-54](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L51-L54).
* Point lookups rely strictly on object references and functional constraints (`pointKey`) rather than mutable tag names, avoiding duplication if tagging schemes are renamed [src/iec61850/iec61850_client/AGENTS.md:55-56](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md#L55-L56).

---

## IEC 61850 MMS Server (Gateway) Architecture and Operation

The IEC 61850 server driver (`iec61850_server`) acts as an IEC 61850-90-2 gateway, exposing JSON-SCADA realtime database points as an MMS server to external SCADA clients, RTUs, or master stations [src/iec61850/iec61850_server/AGENTS.md:1-7](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L1-L7).

### Model Builder and Object Hierarchy

The server model is constructed once upon startup via `model_builder.go`, translating configuration topics and `realtimeData` collection points into a standardized Logical Device (LD) / Logical Node (LN) / Common Data Class (CDC) hierarchy (e.g., `GGIO`, `WYE`, `DPC`) [src/iec61850/iec61850_server/AGENTS.md:28](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L28).

```mermaid
graph TD
    subgraph "Server Model Pipeline [src/iec61850/iec61850_server]"
        MB["model_builder.go: BuildModel"] --> LN["Logical Nodes (LLN0, GGIO1)"]
        LN --> DS["Data Sets (DO-level FCDAs)"]
        DS --> RCB["Report Control Blocks (BRCB/URCB)"]
        MB --> SRV["server.go: server.New"]
    end
```
*Sources: [src/iec61850/iec61850_server/AGENTS.md:28](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L28), [src/iec61850/iec61850_server/model_builder.go:1-50](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/model_builder.go#L1-L50)*

Data sets utilize DO-level Functional Constraint Data Attributes (FCDAs) to package value, quality, and timestamp together into a single structure [src/iec61850/iec61850_server/AGENTS.md:50-52](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L50-L52).

### Real-Time Change Stream Synchronization

The server subscribes to MongoDB change streams on the `realtimeData` collection using `change_stream.go` [src/iec61850/iec61850_server/AGENTS.md:31](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L31).
* Point updates trigger batched evaluations in `update_loop.go`, mapping JSON-SCADA quality bits to IEC 61850 quality attributes (validity, overflow, out of range) [src/iec61850/iec61850_server/AGENTS.md:32](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L32).
* If the change stream disconnects, `resyncPoints` re-reads all points to ensure state consistency [src/iec61850/iec61850_server/AGENTS.md:64](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L64).

### Control Handler and Command Dispatch

Incoming control operations (`Oper` / `SBO`) from remote MMS clients are intercepted by the control handler in `controls.go` [src/iec61850/iec61850_server/AGENTS.md:33](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L33).
* The handler executes under the server model's write lock on the connection goroutine and must remain non-blocking [src/iec61850/iec61850_server/AGENTS.md:59-63](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L59-L63).
* Commands are queued and asynchronously inserted into MongoDB's `commandsQueue` collection [src/iec61850/iec61850_server/AGENTS.md:33,60](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L33).
* Control requests flagged with test mode (`Blocked-by-mode`) or targeting status points lacking operational attributes are rejected in compliance with IEC 61850 safety rules [src/iec61850/iec61850_server/AGENTS.md:66-78](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L66-L78).

### Server Security and Peer Identification

The server uses `secevents.go` and `tlsconf.go` to enforce TLS cipher selection, client certificate verification, allow-lists (`IPAddresses`), and peer identification (`stats.peerIdentity`) [src/iec61850/iec61850_server/AGENTS.md:34-42](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L34-L42). Handshake errors and unauthorized command attempts generate security event records written to the `secEvents` collection via `go-common/jssecevents` [src/iec61850/iec61850_server/AGENTS.md:42](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md#L42).

---

## Configuration Model and MongoDB Collections

Both the client and server drivers share common MongoDB configuration schemas stored in `protocolDriverInstances` and `protocolConnections` [src/iec61850/iec61850_client/README.md:17-62](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L17-L62), [src/iec61850/iec61850_server/config.go:43-80](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/config.go#L43-L80).

### Protocol Instances Document Example
```json
{
  "protocolDriver": "IEC61850",
  "protocolDriverInstanceNumber": 1,
  "enabled": true,
  "logLevel": 1,
  "nodeNames": ["mainNode"],
  "activeNodeName": "mainNode"
}
```
*Sources: [src/iec61850/iec61850_client/README.md:17-29](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L17-L29)*

### Protocol Connections Document Example
```json
{
  "protocolDriver": "IEC61850",
  "protocolDriverInstanceNumber": 1.0,
  "protocolConnectionNumber": 101.0,
  "name": "IED1",
  "enabled": true,
  "commandsEnabled": true,
  "ipAddresses": ["192.168.0.10:102"],
  "topics": ["DemoMeasurement/LLN0.RP.urcb01"],
  "autoCreateTags": true,
  "giInterval": 300,
  "class0ScanInterval": 300,
  "useSecurity": false
}
```
*Sources: [src/iec61850/iec61850_client/README.md:46-62](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md#L46-L62)*

---
Sources:
- [src/iec61850/iec61850_client/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/AGENTS.md)
- [src/iec61850/iec61850_client/config.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/config.go)
- [src/iec61850/iec61850_client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/README.md)
- [src/iec61850/iec61850_client/reports.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/reports.go)
- [src/iec61850/iec61850_client/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/connection.go)
- [src/iec61850/iec61850_client/rcb_claim_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_client/rcb_claim_test.go)
- [src/iec61850/iec61850_server/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/AGENTS.md)
- [src/iec61850/iec61850_server/config.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61850/iec61850_server/config.go)

---
