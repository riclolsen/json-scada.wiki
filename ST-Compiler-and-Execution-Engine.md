# ST Compiler and Execution Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/iec61131-go/examples/level_control/main.st](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/main.st)
- [src/iec61131-go/examples/level_control/pid.st](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/pid.st)
- [src/iec61131-go/examples/level_control/setup-demo.js](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/setup-demo.js)
- [src/iec61131-go/examples/tank_cleaning/main.st](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/main.st)
- [src/iec61131-go/examples/tank_cleaning/project.json](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/project.json)
- [src/iec61131-go/examples/tank_cleaning/types.st](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/types.st)
- [src/iec61131-go/internal/app/methods_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/methods_test.go)
- [src/iec61131-go/internal/autotag/autotag_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag_test.go)
- [src/iec61131-go/internal/engine/build.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go)
- [src/iec61131-go/internal/engine/features_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go)

</details>



## Purpose and Scope
This document details the Structured Text (ST) compilation, static analysis, coercion pipeline, and runtime execution semantics within the `{json:scada}` Go soft-PLC runtime (`iec61131-go`). It covers how Structured Text source code and project metadata (`project.json`) are validated, analyzed for type safety, coerced into runtime variables, and executed within a deterministic scan cycle mapped to `{json:scada}` realtime data nodes and command queues.

Sources: [src/iec61131-go/internal/engine/build.go:1-78](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L1-L78), [src/iec61131-go/examples/tank_cleaning/project.json:1-45](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/project.json#L1-L45)

---

## 1. Project Build and Analysis Pipeline
The compilation and analysis pipeline transforms raw `.st` source files and project declarations into an executable PLC resource. The pipeline executes validation, syntax parsing, semantic analysis (`Analyze`), role assignment, and runtime resource construction (`Build`).

### Analysis and Build Architecture
The diagram below illustrates how project inputs flow through the analysis and build stages to instantiate the Go runtime engine.

```mermaid
graph TD
    subgraph "Project Sources"
        A[("project.json")]
        B[("*.st Sources")]
    end
    subgraph "Engine Pipeline"
        C["project.LoadDir / Normalize"] --> D["engine.Analyze(p)"]
        D --> E{{"Analysis OK?"}}
        E -- "No" --> F["Diagnostic Errors"]
        E -- "Yes" --> G["engine.Build(o Options)"]
    end
    subgraph "Runtime Entity Space"
        G --> H["runtime.Runtime"]
        G --> I["engine.Resource"]
        H --> J["runtime.TagDef"]
    end
    A --> C
    B --> C

    style A fill:#fff,stroke:#000,stroke-width:2px
    style B fill:#fff,stroke:#000,stroke-width:2px
    style C fill:#fff,stroke:#000,stroke-width:2px
    style D fill:#fff,stroke:#000,stroke-width:2px
    style E fill:#fff,stroke:#000,stroke-width:2px
    style F fill:#fff,stroke:#000,stroke-width:2px
    style G fill:#fff,stroke:#000,stroke-width:2px
    style H fill:#fff,stroke:#000,stroke-width:2px
    style I fill:#fff,stroke:#000,stroke-width:2px
    style J fill:#fff,stroke:#000,stroke-width:2px
```

*Figure 1: ST Compiler Build and Analysis Pipeline.*

The `Build` function ([src/iec61131-go/internal/engine/build.go:115-227](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L115-L227)) validates bindings against the analysis results, maps variables to operational roles, initializes state variables, and registers tag definitions with the underlying Nautilus runtime.

Sources: [src/iec61131-go/internal/engine/build.go:115-227](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L115-L227), [src/iec61131-go/internal/engine/features_test.go:18-35](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go#L18-L35)

---

## 2. Variable Roles and Data Binding
Variables declared across programs using `VAR_EXTERNAL` are categorized into specific operational roles during the build phase. These roles dictate how data flows between the soft-PLC execution engine and the `{json:scada}` `realtimeData` collection.

| Role | Constant / Definition | Description |
| :--- | :--- | :--- |
| **State** | `RoleState` ([src/iec61131-go/internal/engine/build.go:29](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L29)) | Owned entirely by the logic or retained across restarts. |
| **Input** | `RoleInput` ([src/iec61131-go/internal/engine/build.go:30](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L30)) | Read from `{json:scada}` `realtimeData` at the beginning of each scan cycle. |
| **Output** | `RoleOutput` ([src/iec61131-go/internal/engine/build.go:31](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L31)) | Published from the PLC engine to `{json:scada}` realtime variables upon scan completion. |
| **Setpoint** | `RoleSetpoint` ([src/iec61131-go/internal/engine/build.go:32](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L32)) | Operator-writable variables commanded via SCADA UI/API, published back as read-back values. |

During `Build`, the engine checks that variable declarations match expected types and verifies that input/output bindings do not conflict (e.g., a variable cannot simultaneously be bound as an input and a state variable without explicit exception) ([src/iec61131-go/internal/engine/build.go:130-191](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L130-L191)).

Sources: [src/iec61131-go/internal/engine/build.go:24-78](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L24-L78), [src/iec61131-go/internal/engine/build.go:115-195](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L115-L195)

---

## 3. Coercion and Type Safety
Type checking ensures strict alignment between Structured Text variable types and SCADA tag attributes. When initializing state variables or processing command arguments, the engine coerces values into their designated scalar types (`KindBool`, `KindInt`, `KindReal`, `KindString`, `KindTime`) ([src/iec61131-go/internal/engine/build.go:103-107](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/build.go#L103-L107)).

Method arguments passed via SCADA command payloads (e.g., `valueString` containing JSON objects like `{"Clean_Seconds": 20, "Clean_Rinse": true}`) are validated against method definitions and coerced into the appropriate parameter types before execution ([src/iec61131-go/internal/app/methods_test.go:21-58](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/methods_test.go#L21-L58)).

Sources: [src/iec61131-go/internal/engine/features_test.go:37-78](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/engine/features_test.go#L37-L78), [src/iec61131-go/internal/app/methods_test.go:21-58](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/app/methods_test.go#L21-L58)

---

## 4. Supported Language Features and Runtime Semantics
The IEC 61131-3 Structured Text compiler and execution engine support a rich subset of industrial control constructs:

- **Program Units and Function Blocks**: Modular encapsulation of logic, such as the PID controller loop ([src/iec61131-go/examples/level_control/pid.st:6-61](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/pid.st#L6-L61)) and tank cleaning control logic ([src/iec61131-go/examples/tank_cleaning/main.st:5-56](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/main.st#L5-L56)).
- **Standard Timers and Operators**: Built-in function blocks like `TON` (Timer On Delay), arithmetic functions (`ABS`, `MAX`, `MIN`, `LIMIT`), and trigonometric calculations (`SIN`).
- **PLCopen Method Handlers**: Standardized `Execute`, `Busy`, `Done`, `Error`, and `ErrorID` handshakes triggered by operator commands (e.g., the `Clean` method in tank cleaning or `Ramp` method in level control) ([src/iec61131-go/examples/level_control/main.st:88-143](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/main.st#L88-L143), [src/iec61131-go/examples/tank_cleaning/main.st:31-55](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/main.st#L31-L55)).
- **Deterministic Scan Cycles**: Periodic execution governed by `scanMs` parameters defined in `project.json` or task configurations ([src/iec61131-go/examples/tank_cleaning/project.json:1-4](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/project.json#L1-L4)).

### Execution Semantics and Scan Flow
The runtime evaluation semantics follow a strict input-read, logic-execute, output-write cycle.

```mermaid
graph TD
    subgraph "Scan Cycle Execution"
        A["Read Inputs from realtimeData"] --> B["Execute Main Task Program"]
        B --> C["Process Function Blocks & Timers"]
        C --> D["Evaluate PLCopen Methods & Commands"]
        D --> E["Publish Outputs & Setpoints to realtimeData"]
    end

    style A fill:#fff,stroke:#000,stroke-width:2px
    style B fill:#fff,stroke:#000,stroke-width:2px
    style C fill:#fff,stroke:#000,stroke-width:2px
    style D fill:#fff,stroke:#000,stroke-width:2px
    style E fill:#fff,stroke:#000,stroke-width:2px
```

*Figure 2: Deterministic Runtime Scan Cycle.*

Sources: [src/iec61131-go/examples/level_control/pid.st:1-61](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/pid.st#L1-L61), [src/iec61131-go/examples/level_control/main.st:1-156](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/main.st#L1-L156), [src/iec61131-go/examples/tank_cleaning/main.st:1-56](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/main.st#L1-L56)

---

## 5. Auto-Tagging and AdminUI Integration
Projects defined in Structured Text automatically generate corresponding SCADA database tags and command mappings through the `autotag` planning module ([src/iec61131-go/internal/autotag/autotag_test.go:18-52](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag_test.go#L18-L52)).

When a project is deployed:
1. Struct members and global variables are analyzed to determine analog, digital, or JSON tag representations ([src/iec61131-go/internal/autotag/autotag_test.go:34-42](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag_test.go#L34-L42)).
2. Alarm specifications (`hi`, `hihi`, `lo`, `state`, hysteresis) defined in `project.json` are mapped to tag properties ([src/iec61131-go/internal/autotag/autotag_test.go:54-82](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag_test.go#L54-L82)).
3. PLCopen methods are registered as command addresses (e.g., `method:Clean`) ([src/iec61131-go/internal/autotag/autotag_test.go:43-46](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag_test.go#L43-L46)).

Sources: [src/iec61131-go/internal/autotag/autotag_test.go:18-82](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/internal/autotag/autotag_test.go#L18-L82), [src/iec61131-go/examples/tank_cleaning/project.json:1-45](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/tank_cleaning/project.json#L1-L45)

---
