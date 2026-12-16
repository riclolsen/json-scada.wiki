# PLC Project Authoring and Examples

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/AdminUI/src/components/Iec61131Tab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/Iec61131Tab.vue)
- [src/iec61131-go/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md)
- [src/iec61131-go/examples/level_control/main.st](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/main.st)
- [src/iec61131-go/examples/level_control/pid.st](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/pid.st)
- [src/iec61131-go/examples/level_control/setup-demo.js](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/setup-demo.js)
- [src/iec61131-go/internal/app/commands_in.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/commands_in.go)
- [src/iec61131-go/internal/app/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/connection.go)
- [src/iec61131-go/internal/app/methods.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/methods.go)
- [src/iec61131-go/internal/autotag/autotag.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go)
- [src/iec61131-go/internal/cli/cli.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/cli/cli.go)
- [src/iec61131-go/internal/commands/outbound.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/commands/outbound.go)
- [src/iec61131-go/internal/commands/outbound_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/commands/outbound_test.go)
- [src/iec61131-go/internal/engine/analyze.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/analyze.go)
- [src/iec61131-go/internal/engine/coerce.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/coerce.go)
- [src/iec61131-go/internal/engine/features_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go)
- [src/iec61131-go/internal/engine/review_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/review_test.go)
- [src/iec61131-go/internal/mongoio/mongoio.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/mongoio.go)
- [src/iec61131-go/internal/mongoio/pending_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/pending_test.go)
- [src/iec61131-go/internal/project/store.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/project/store.go)

</details>



This page documents project authoring, schema design, auto-tag generation, field I/O synchronization, command processing, and reference implementation examples for the JSON-SCADA Soft-PLC runtime (`iec61131-go`).

---

## 1. Project Structure and MongoDB Storage (`project.json`)

IEC 61131-3 programs run as resources within the `IEC61131` protocol driver [src/iec61131-go/README.md:1-15](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L1-L15). Projects can be stored either as a local file system directory (`projectSource: "file"`) or deployed directly via MongoDB (`projectSource: "mongodb"`).

### Project Manifest (`project.json`)
A project bundle consists of a manifest file named `project.json` along with source text files (`.st`, `.ld`, `.fbd`, `.sfc`) [src/iec61131-go/README.md:69-94](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L69-L94), [src/iec61131-go/internal/project/store.go:33-67](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/project/store.go#L33-L67). The manifest defines tasks, external variable mappings (`inputs`), persistent/retained variables (`state`), trigger rules (`commandOutputs`), tag presentation metadata (`tags`), and callable procedures (`methods`) [src/iec61131-go/README.md:71-110](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L71-L110).

The Go storage layer (`project` package) manages parsing, validation, and historical versioning in MongoDB [src/iec61131-go/internal/project/store.go:26-31](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/project/store.go#L26-L31) using three primary collections:
- `iec61131Projects`: Stores working copies and active deployed snapshots [src/iec61131-go/internal/project/store.go:27-29](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/project/store.go#L27-L29).
- `iec61131ProjectHistory`: Archives every successful deployment version for rollback [src/iec61131-go/README.md:121-125](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L121-L125), `[src/iec61131-go/internal/project/store.go:29](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/project/store.go#L29).`
- `iec61131Retain`: Persists variable states marked with `retain: true` across restarts and failovers [src/iec61131-go/README.md:38-39](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L38-L39), [src/iec61131-go/internal/project/store.go:30](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/project/store.go#L30).

```mermaid
graph TD
    subgraph "Natural Language & Authoring Space"
        A["Project Directory"] -->|"project.LoadDir"| B["Project Manifest project.json"]
        C["MongoDBiec61131Projects"] -->|"project.LoadDeployed"| D["Deployed Snapshot"]
    end
    subgraph "Code Entity Space"
        B -->|"project.SaveDir"| E["project.Project Struct"]
        D --> E
        E -->|"engine.Analyze"| F["engine.Analysis Struct"]
    end

    classDef default stroke:#000,fill:none;
```
*Figure 1: Project Authoring to Analysis Pipeline Mapping.*

Sources: [src/iec61131-go/README.md:67-126](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L67-L126), [src/iec61131-go/internal/project/store.go:33-118](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/project/store.go#L33-L118)

---

## 2. Auto-Tag Creation (`autotag` package)

When a project is deployed or loaded, the `autotag` package inspects the compiled variable layout (`engine.Analysis`) and automatically synchronizes the required tags in the `realtimeData` collection [src/iec61131-go/internal/autotag/autotag.go:7-146](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L7-L146).

### Tag Generation Rules
1. **Supervised Tags**: Created for every program variable (excluding skipped inputs, quality flags, and feedback variables) and specific nested elements declared in the project's `tags` section [src/iec61131-go/internal/autotag/autotag.go:60-62, 137-160](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L60-L62).
2. **Command Tags**: Created for operator-writable variables (`setpoints`) and callable `methods` [src/iec61131-go/internal/autotag/autotag.go:63-67, 161-187](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L63-L67).
3. **Diagnostic Tags**: A standard set of internal metrics is provisioned for every connection, tracking runtime execution health [src/iec61131-go/internal/autotag/autotag.go:36-53, 188-192](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L36-L53). These include:
   - `$running`: PLC execution state (`digital`) [src/iec61131-go/internal/autotag/autotag.go:37](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L37)
   - `$faulting`: Logic fault status (`digital`) [src/iec61131-go/internal/autotag/autotag.go:38](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L38)
   - `$scanCount`: Total scans since startup (`analog`) [src/iec61131-go/internal/autotag/autotag.go:40](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L40)
   - `$scanAvgMs` / `$scanMaxMs`: Scan duration timings (`analog`) [src/iec61131-go/internal/autotag/autotag.go:41-42](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L41-L42)
   - `$execUs`: Logic execution time in microseconds (`analog`) [src/iec61131-go/internal/autotag/autotag.go:44](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L44)

```mermaid
graph TD
    subgraph "Natural Language & Authoring Space"
        Req["Project Variable Definitions"] -->|"autotag.MakePlan"| Plan["autotag.Plan Struct"]
    end
    subgraph "Code Entity Space"
        Plan -->|"autotag.NewTag"| RT["realtimeData Collection"]
        Diag["autotag.Diagnostics Array"] -->|"Append Missing"| RT
    end

    classDef default stroke:#000,fill:none;
```
*Figure 2: Auto-Tag Planning and Synchronization Workflow.*

Sources: [src/iec61131-go/internal/autotag/autotag.go:7-194](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag.go#L7-L194)

---

## 3. Command I/O and Variable Binding Architecture

Field I/O synchronization is handled by the `mongoio` package, acting as a bridge between the runtime execution engine and JSON-SCADA's `realtimeData` database [src/iec61131-go/internal/mongoio/mongoio.go:7-11](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/mongoio.go#L7-L11) [src/iec61131-go/internal/app/connection.go:22](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/connection.go#L22).

### Scan Cycle Data Flow
1. **Input Read Phase**: At the start of each scan cycle, `mongoio.Driver.ReadInputs()` executes batched database reads to populate bound input variables from `realtimeData` [src/iec61131-go/internal/mongoio/mongoio.go:8-9, 215-230](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/mongoio.go#L8-L9).
2. **Logic Execution**: The `nautilus` execution engine evaluates tasks using the updated inputs.
3. **Output Publishing Phase**: Modified outputs are written back to MongoDB as `sourceDataUpdate` documents, subject to throttling constraints (`OutputMinIntervalMs`) and quality validation checks [src/iec61131-go/internal/mongoio/mongoio.go:9-10, 81-85](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/mongoio.go#L9-L10) [src/iec61131-go/README.md:58-59](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/README.md#L58-L59).

### Inbound Operator Commands and Methods
Operator commands and RPC-style methods queued in `commandsQueue` are received by `app.Connection.commandLoop` [src/iec61131-go/internal/app/commands_in.go:38-49](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/commands_in.go#L38-L49).
- **Validation**: `validate()` checks expiry, connection status, run mode, write permissions, and type safety against variable metadata (`engine.Resource.RoleOf`) [src/iec61131-go/internal/app/commands_in.go:62-99](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/commands_in.go#L62-L99).
- **Execution & Confirmation**: Validated commands update the internal resource state via `res.Write()` or `res.WriteAll()`, and `confirmWatch` / `followMethod` monitors execution progress before updating command queue acknowledgements [src/iec61131-go/internal/app/commands_in.go:185-193](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/commands_in.go#L185-L193), [src/iec61131-go/internal/app/methods.go:157-171](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/methods.go#L157-L171).

```mermaid
graph TD
    subgraph "Natural Language & Authoring Space"
        Op["Operator Command / RPC"] --> Q["commandsQueue Collection"]
    end
    subgraph "Code Entity Space"
        Q -->|"Connection.commandLoop"| Val["app.validate()"]
        Val -->|"res.Write()"| Res["engine.Resource State"]
        Res -->|"mongoio.Driver"| DB["realtimeData Collection"]
    end

    classDef default stroke:#000,fill:none;
```
*Figure 3: Command Routing and State Update Pipeline.*

Sources: [src/iec61131-go/internal/app/connection.go:135-144](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/connection.go#L135-L144), [src/iec61131-go/internal/app/commands_in.go:38-193](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/commands_in.go#L38-L193), [src/iec61131-go/internal/mongoio/mongoio.go:7-11](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/mongoio/mongoio.go#L7-L11)

---

## 4. PLC Project Examples (`level_control` and `tank_cleaning`)

The runtime includes built-in reference projects used for testing and validation [src/iec61131-go/internal/engine/features_test.go:18-35, 80-97](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go#L18-L35).

### Level Control Example (`examples/level_control`)
Demonstrates continuous process control using a proportional-integral-derivative (PID) loop algorithm (`pid.st`) combined with sequence management (`main.st`) [src/iec61131-go/internal/engine/features_test.go:80-97](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go#L80-L97) [src/iec61131-go/examples/level_control/pid.st:1](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/pid.st#L1) [src/iec61131-go/examples/level_control/main.st:1](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/main.st#L1).
- **Inputs**: Tank level sensors and setpoints.
- **Methods**: Service routines exposed as executable RPC functions.
- **SVG Bindings**: Visualized via `svg/plc_level_control.svg`.

### Tank Cleaning Example (`examples/tank_cleaning`)
Demonstrates discrete state machine logic and interlocking sequences.
- **Variables**: Structured types (`Tank`) and analog timers (`Clean_Seconds`) [src/iec61131-go/internal/engine/features_test.go:18-31](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go#L18-L31) [src/iec61131-go/examples/tank_cleaning/main.st:1](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/main.st#L1).
- **Verification**: Validated during build analysis routines to ensure strict type safety across external boundaries [src/iec61131-go/internal/engine/features_test.go:18-35](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go#L18-L35).

Sources: [src/iec61131-go/internal/engine/features_test.go:18-35, 80-97](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go#L18-L35)

---
