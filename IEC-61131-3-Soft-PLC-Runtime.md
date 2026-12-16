# IEC 61131-3 Soft-PLC Runtime

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mongo_seed/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/AGENTS.md)
- [mongo_seed/init-demo.sh](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/init-demo.sh)
- [mongo_seed/init.sh](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/init.sh)
- [src/AdminUI/src/components/Iec61131Tab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/Iec61131Tab.vue)
- [src/iec61131-go/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md)
- [src/iec61131-go/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md)
- [src/iec61131-go/examples/level_control/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/README.md)
- [src/iec61131-go/internal/app/commands_in.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/commands_in.go)
- [src/iec61131-go/internal/app/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/connection.go)
- [src/iec61131-go/internal/app/methods.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/methods.go)
- [src/iec61131-go/internal/autotag/autotag.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go)
- [src/iec61131-go/internal/cli/cli.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/cli/cli.go)
- [src/iec61131-go/internal/commands/outbound.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/commands/outbound.go)
- [src/iec61131-go/internal/commands/outbound_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/commands/outbound_test.go)
- [src/iec61131-go/internal/engine/analyze.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/analyze.go)
- [src/iec61131-go/internal/engine/coerce.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/coerce.go)
- [src/iec61131-go/internal/engine/review_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/review_test.go)
- [src/iec61131-go/internal/mongoio/mongoio.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/mongoio.go)
- [src/iec61131-go/internal/mongoio/pending_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/pending_test.go)
- [src/iec61131-go/internal/project/store.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/project/store.go)
- [src/n8n-client/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/n8n-client/AGENTS.md)

</details>



## Purpose and Scope

The IEC 61131-3 Soft-PLC Runtime (`iec61131-go`) executes IEC 61131-3 programs (Structured Text, Ladder Diagram, Function Block Diagram, and Sequential Function Chart) as first-class resources inside the JSON-SCADA platform [src/iec61131-go/AGENTS.md:1-10](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L1-L10). Each `protocolConnections` document configured for the `IEC61131` driver acts as an independent PLC resource managed by the embedded `nautilus` execution engine [src/iec61131-go/README.md:1-12](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L1-L12).

This parent page provides a high-level overview of the Soft-PLC project model, execution scan cycle, tag bindings, command architecture, and integration points. For deep technical specifications on compilation semantics and project authoring, refer to the child pages:
- For compiler stages and language features, see [ST Compiler and Execution Engine](/riclolsen/json-scada/wiki/ST-Compiler-and-Execution-Engine)
- For storage format and reference examples, see [PLC Project Authoring and Examples](/riclolsen/json-scada/wiki/PLC-Project-Authoring-and-Examples)

Sources: [src/iec61131-go/AGENTS.md:1-10](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L1-L10), [src/iec61131-go/README.md:1-12](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L1-L12)

---

## Soft-PLC Runtime Architecture & Component Model

The soft-PLC runtime operates as a standalone Go service (`bin/iec61131-runtime`) managed via Supervisor or Windows services [src/iec61131-go/AGENTS.md:30-32](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L30-L32). Within the application process, `app.Env` coordinates multiple `app.Connection` instances [src/iec61131-go/internal/app/connection.go:48-96](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/connection.go#L48-L96). Each connection maps a protocol connection configuration to a specific project, utilizing specialized internal packages for field I/O (`mongoio`), state retention (`retainstore`), command processing (`commands`), and auto-tagging (`autotag`).

```mermaid
graph TD
    subgraph "Code Entity Space: iec61131-go"
        A["app.Env"] --> B["app.Connection"]
        B --> C["engine.Resource"]
        B --> D["mongoio.Driver"]
        B --> E["commands.Outbound"]
        B --> F["retainstore.Store"]
        C --> G["engine.Analysis"]
        D --> H["autotag.MakePlan"]
    end

    subgraph "MongoDB Collections"
        I[protocolConnections] -.- B
        J[iec61131Projects] -.- B
        K[realtimeData] -.- D
        L[commandsQueue] -.- E
        M[iec61131Retain] -.- F
    end

    title "Soft-PLC Runtime Component Model"
```
Sources: [src/iec61131-go/AGENTS.md:33-51](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L33-L51), [src/iec61131-go/internal/app/connection.go:48-96](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/connection.go#L48-L96)

---

## Scan Cycle and Execution Semantics

The execution model follows a strict cyclic scan pattern coordinated by `app.Connection` and executed within `engine.Resource`. At the start of every scan, `mongoio.Driver` performs a batched MongoDB read of all bound input tags [src/iec61131-go/internal/mongoio/mongoio.go:7-11](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/mongoio.go#L7-L11). The `engine.Resource` evaluates tasks sequentially, updating the in-memory variable space. Finally, outputs are filtered and published back to `realtimeData` via change-only `sourceDataUpdate` writes, while `commands.Outbound` evaluates edge-triggered or change-triggered PLC outputs.

```mermaid
sequenceDiagram
    participant C as app.Connection
    participant IO as mongoio.Driver
    participant ENG as engine.Resource
    participant OUT as commands.Outbound
    participant DB as realtimeData

    loop Cyclic Scan
        C->>IO: ReadInputs()
        IO->>DB: Batched find()
        DB-->>IO: Return values & quality
        IO-->>ENG: Update input variables
        C->>ENG: Execute tasks
        ENG-->>OUT: OnScan() variable evaluation
        OUT->>DB: Enqueue outbound commands
        C->>IO: Publish modified outputs
        IO->>DB: sourceDataUpdate
    end

    title "Cyclic Scan and Data Flow Execution"
```
Sources: [src/iec61131-go/AGENTS.md:52-58](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L52-L58), [src/iec61131-go/internal/mongoio/mongoio.go:7-11](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/mongoio.go#L7-L11), [src/iec61131-go/internal/commands/outbound.go:161-214](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/commands/outbound.go#L161-L214)

---

## Tag Binding and Auto-Tagging Integration

Projects declare inputs, states, command outputs, and tag property definitions in `project.json` [src/iec61131-go/README.md:71-110](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L71-L110). To minimize engineering overhead, `autotag.MakePlan` automatically provisions missing supervised tags for program variables, command tags for operator setpoints and methods, and platform diagnostic tags (such as `$running`, `$faulting`, `$scanCount`, and `$execUs`) [src/iec61131-go/internal/autotag/autotag.go:7-13](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L7-L13). Tag descriptions, units, priority levels, and alarm thresholds declared in project specifications are applied directly to MongoDB tag documents upon deployment.

Sources: [src/iec61131-go/README.md:107-108](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L107-L108), [src/iec61131-go/internal/autotag/autotag.go:7-53](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L7-L53)

---

## Command Processing and Method Execution

The soft-PLC runtime processes two directions of commands:
1. **Inbound Operator Commands:** Handled via `commandsQueue` subscriptions and validated by `app.Connection` (`commands_in.go`). Setpoint writes verify permissions, PLC run state, and data type coercion before updating resource variables [src/iec61131-go/internal/app/commands_in.go:38-99](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/commands_in.go#L38-L99). Method executions (`methods.go`) trigger complex state procedures with argument mapping, busy checks, and asynchronous completion tracking [src/iec61131-go/internal/app/methods.go:119-171](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/methods.go#L119-L171).
2. **Outbound PLC Commands:** Managed by `commands.Outbound`, allowing PLC logic to command tags belonging to other protocol drivers via rising-edge or change-detection triggers [src/iec61131-go/internal/commands/outbound.go:75-160](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/commands/outbound.go#L75-L160).

Sources: [src/iec61131-go/internal/app/commands_in.go:38-99](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/commands_in.go#L38-L99), [src/iec61131-go/internal/app/methods.go:119-171](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/methods.go#L119-L171), [src/iec61131-go/internal/commands/outbound.go:75-160](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/commands/outbound.go#L75-L160)

---

## AdminUI and Ecosystem Integration

The runtime integrates seamlessly with other JSON-SCADA subsystems:
- **AdminUI:** The `Iec61131Tab.vue` component hosted within `PlcProgramsPage.vue` provides project editing, version history control, and manual deploy triggers [src/iec61131-go/AGENTS.md:18-21](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L18-L21).
- **MCP Server:** AI agents interact with projects and collections through `mcp-json-scada-db` tools defined in `tools/iec61131.ts` [src/iec61131-go/AGENTS.md:18-21](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L18-L21).
- **Displays:** Synoptic HMI displays (such as `svg/plc_level_control.svg`) bind directly to soft-PLC tags and method command interfaces [src/iec61131-go/AGENTS.md:16-17](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L16-L17).

Sources: [src/iec61131-go/AGENTS.md:16-21](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/AGENTS.md#L16-L21)

---

## Child Pages Reference

For further technical depth, please proceed to the child documentation pages:
- **[ST Compiler and Execution Engine](/riclolsen/json-scada/wiki/ST-Compiler-and-Execution-Engine)** — Program build, analysis, coercion stages, and runtime evaluation semantics.
- **[PLC Project Authoring and Examples](/riclolsen/json-scada/wiki/PLC-Project-Authoring-and-Examples)** — Project schema storage (`project.json`), auto-tagging configuration, and reference implementations like `level_control` and `tank_cleaning`.

---
