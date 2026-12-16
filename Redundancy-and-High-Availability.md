# Redundancy and High Availability

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/cs_custom_processor/src/cs_custom_processor.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/cs_custom_processor.ts)
- [src/cs_custom_processor/src/customized_module.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/customized_module.ts)
- [src/cs_custom_processor/src/jsonscada/config.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/config.ts)
- [src/cs_custom_processor/src/jsonscada/connection-manager.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/connection-manager.ts)
- [src/cs_custom_processor/src/jsonscada/index.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/index.ts)
- [src/cs_custom_processor/src/jsonscada/logger.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/logger.ts)
- [src/cs_custom_processor/src/jsonscada/redundancy.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts)
- [src/cs_custom_processor/src/jsonscada/types.ts](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/types.ts)
- [src/mongofw/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/AGENTS.md)
- [src/mongofw/README.md](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md)
- [src/mongowr/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/AGENTS.md)
- [src/mongowr/README.md](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md)
- [src/n8n-client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/README.md)
- [src/n8n-client/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/app-defs.js)
- [src/n8n-client/filters.js](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/filters.js)
- [src/n8n-client/http-listener.js](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/http-listener.js)
- [src/n8n-client/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/load-config.js)
- [src/n8n-client/redundancy.js](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/redundancy.js)
- [src/n8n-client/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/simple-logger.js)
- [src/n8n-client/tags-creation.js](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/tags-creation.js)
- [src/n8n-client/webhook-push.js](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/webhook-push.js)

</details>



This page documents the decentralized, state-based redundancy control mechanism implemented in JSON-SCADA for protocol drivers, data processors, and one-way replication pipelines. It details active/standby failover, heartbeat tracking via MongoDB collections, and the Go-based arbitration library (`jsredundancy`) which provides clock-skew-immune failover.

Sources: [src/go-common/jsredundancy/jsredundancy.go:19-64](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L19-L64), [src/mongowr/README.md:55-60](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L55-L60)

## Redundancy Control Mechanism

JSON-SCADA uses a state-based redundancy architecture where driver instances, data processors, and replication agents coordinate via shared MongoDB collections (`protocolDriverInstances` and `processInstances`). This design eliminates the need for an external cluster orchestrator, relying instead on transactional database updates and heartbeat timers.

### Key Fields and Collections

The state coordination relies on documents tracking active nodes and timestamps:
- `protocolDriverInstances`: Tracks active/standby status for protocol drivers.
- `processInstances`: Tracks active/standby status for data processors (`cs_data_processor`, `cs_custom_processor`) and replication forwarders/writers (`mongofw`, `mongowr`) [src/mongowr/README.md:95-96](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L95-L96), [src/mongofw/README.md:37-38](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L37-L38).
- `activeNodeName`: String designating the current active host [src/cs_custom_processor/src/jsonscada/redundancy.ts:91](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L91).
- `activeNodeKeepAliveTimeTag`: Date timestamp updated periodically by the active instance [src/cs_custom_processor/src/jsonscada/redundancy.ts:92](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L92).
- `nodeNames`: Array of allowed hostnames permitted to execute the specific instance [src/cs_custom_processor/src/jsonscada/redundancy.ts:93](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L93).

Title: "Driver and Processor Redundancy State Machine and Code Entities"
```mermaid
graph TD
    subgraph "CodeEntities"
        REDJS["Redundancy"]
        START["Start()"]
        CHECK["ProcessRedundancy()"]
    end

    START --> CHECK
    CHECK -- "Node Matches activeNodeName" --> ACTIVE["ProcessActive = true"]
    ACTIVE --> UPDATE["updateOne activeNodeKeepAliveTimeTag"]

    CHECK -- "Another Node Active" --> STANDBY["ProcessActive = false"]
    STANDBY --> STALE{"Keep-Alive Stale?"}
    STALE -- "Yes" --> TAKEOVER["Set activeNodeName = localNode"]
    TAKEOVER --> ACTIVE
```
Sources: [src/cs_custom_processor/src/jsonscada/redundancy.ts:41-173](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L41-L173)

Sources: [src/cs_custom_processor/src/jsonscada/redundancy.ts:41-173](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L41-L173)

## Go Protocol Driver Redundancy (`jsredundancy`)

Modern Go-based protocol drivers use the shared `jsredundancy` package to arbitrate which node of an instance runs the protocol [src/go-common/jsredundancy/jsredundancy.go:19-64](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L19-L64).

### The Takeover Rule and Clock Skew Immunity

Unlike traditional wall-clock staleness tests which can trigger spurious failovers due to time drift between nodes, the Go implementation uses a consecutive unchanged reading algorithm ported from `Redundancy.cs` [src/go-common/jsredundancy/jsredundancy.go:23-29](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L23-L29).

- **`TickPeriod`**: Defined as `5 * time.Second`, determining how frequently arbitration runs [src/go-common/jsredundancy/jsredundancy.go:81-83](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L81-L83).
- **`KeepAliveCountLimit`**: Set to `4`, meaning a standby node tolerates up to 4 consecutive unchanged readings of the active node's keep-alive timestamp before initiating a takeover [src/go-common/jsredundancy/jsredundancy.go:84-86](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L84-L86).
- **Effective Takeover Latency**: Approximately 25 to 30 seconds `(KeepAliveCountLimit + 1) * TickPeriod` [src/go-common/jsredundancy/jsredundancy.go:31-34](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L31-L34).
- **Consecutive Reset Logic**: The stall counter (`stallCounter`) resets whenever the active node's keep-alive successfully advances. This prevents separate short stalls from accumulating and incorrectly penalizing a flaky-but-live active node [src/go-common/jsredundancy/jsredundancy.go:36-48](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L36-L48).

Title: "Go Redundancy Controller and Stall Counter Code Entities"
```mermaid
graph TD
    subgraph "CodeEntities"
        CTRL["Controller"]
        COUNTER["stallCounter"]
        OBSERVE["observe()"]
    end

    CTRL --> OBSERVE
    OBSERVE --> COUNTER
    COUNTER -- "Keep-Alive Unchanged" --> INC["count++"]
    INC --> CHECKLIMIT{"count > 4?"}
    CHECKLIMIT -- "Yes" --> TAKEOVER["Take Over Active Status"]
    COUNTER -- "Keep-Alive Advanced" --> RESET["count = 0"]
```
Sources: [src/go-common/jsredundancy/jsredundancy.go:81-125](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L81-L125)

Sources: [src/go-common/jsredundancy/jsredundancy.go:81-125](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L81-L125)

## Protocol Driver and Processor Behavior

Protocol drivers and processors utilize active/standby states to control execution paths:

- **Inactive (Standby)**: Drivers suspend polling or gate execution to prevent split-brain conditions or duplicate field writes. Data acquisition and database writing can operate conditionally while command execution is strictly gated on the active flag [src/go-common/jsredundancy/jsredundancy.go:53-60](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L53-L60).
- **Active**: The service performs full bidirectional operations, updates connection metrics, and processes commands. Drivers supporting session management hook into `OnActivate` and `OnDeactivate` callbacks [src/go-common/jsredundancy/jsredundancy.go:137-138](https://github.com/riclolsen/json-scada/blob/master/src/go-common/jsredundancy/jsredundancy.go#L137-L138).

Title: "Data Processor Integration with Redundancy State"
```mermaid
graph LR
    subgraph "CodeEntities"
        RED["Redundancy"]
        START["Start()"]
        PROC["ProcessRedundancy()"]
        STATE["ProcessStateIsActive()"]
    end

    START --> PROC
    PROC -- "Updates activeNodeKeepAliveTimeTag" --> DB[(MongoDB)]
    STATE -- "Returns ProcessActive" --> EXEC{"Is Active?"}
    EXEC -- "True" --> RUN["Execute Processing Logic"]
    EXEC -- "False" --> SKIP["Skip Processing"]
```
Sources: [src/cs_custom_processor/src/jsonscada/redundancy.ts:41-184](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L41-L184)

Sources: [src/cs_custom_processor/src/jsonscada/redundancy.ts:41-184](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/redundancy.ts#L41-L184)

## Database and Replication High Availability

JSON-SCADA relies on underlying storage redundancy and instance-level process locking:

- **MongoDB Replica Sets**: Production deployments mandate MongoDB replica sets. Services maintain resilience via connection strings listing multiple replica set members, allowing seamless reconnection during primary failovers via retry loops [src/cs_custom_processor/src/jsonscada/connection-manager.ts:59-96](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/connection-manager.ts#L59-L96).
- **Replication Failover (`mongofw`/`mongowr`)**: Active replication nodes claim and renew ownership through `processInstances`. Expired heartbeats become eligible for takeover after a 30-second timeout [src/mongowr/README.md:95-96](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L95-L96), [src/mongofw/README.md:37-38](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L37-L38).
- **TimescaleDB / PostgreSQL**: Historical data collectors rely on standard PostgreSQL streaming replication for standby promotion.

Sources: [src/cs_custom_processor/src/jsonscada/connection-manager.ts:59-96](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/src/jsonscada/connection-manager.ts#L59-L96), [src/mongowr/README.md:95-96](https://github.com/riclolsen/json-scada/blob/master/src/mongowr/README.md#L95-L96), [src/mongofw/README.md:37-38](https://github.com/riclolsen/json-scada/blob/master/src/mongofw/README.md#L37-L38)

---
