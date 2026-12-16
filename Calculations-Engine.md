# Calculations Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/calculations-go.yml](https://github.com/riclolsen/json-scada/blob/master/.github/workflows/calculations-go.yml)
- [src/calculations/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/calculations/AGENTS.md)
- [src/calculations/README.md](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md)
- [src/calculations/calculations.go](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go)
- [src/calculations/formulas.go](https://github.com/riclolsen/json-scada/blob/master/src/calculations/formulas.go)
- [src/calculations/formulas_test.go](https://github.com/riclolsen/json-scada/blob/master/src/calculations/formulas_test.go)
- [src/calculations/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/calculations/go.mod)
- [src/calculations/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/calculations/go.sum)
- [src/mcp-json-scada-db/src/jsonscada/calculations.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/calculations.ts)

</details>



The Calculations Engine (`src/calculations/`) is a compiled, cyclic calculation service written in Go [src/calculations/AGENTS.md:1-5](https://github.com/riclolsen/json-scada/blob/master/src/calculations/AGENTS.md#L1-L5). Its primary purpose is to compute virtual and derived SCADA points (`origin: "calculated"`) based on predefined formulas and input parcels [src/calculations/README.md:3](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L3). It operates on a fixed periodic cycle (default 2.0 seconds) and communicates entirely through MongoDB (`realtimeData` collection) [src/calculations/calculations.go:50-54](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L50-L54), [src/calculations/README.md:3](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L3).

---

## 1. Architecture and Data Flow

The calculations process follows a simple, high-performance polling and evaluation cycle designed to minimize database write traffic and CPU utilization. Rather than reacting to change streams for every input, it queries configured points, evaluates formulas in memory, and writes results only when output values change [src/calculations/README.md:3](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L3).

### Data Flow Pipeline

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Raw SCADA Acquired Points"] --> B["Periodic Polling Engine"]
        B --> C["Formula Calculation & Quality Check"]
        C --> D["Downstream Alarm & History Pipeline"]
    end
    subgraph "Code Entity Space"
        E["realtimeData collection src/calculations/calculations.go"] --> F["mongoConnect() src/calculations/calculations.go"]
        F --> G["calculate() src/calculations/formulas.go"]
        G --> H["sourceDataUpdate field src/calculations/README.md"]
        H --> I["cs_data_processor src/cs_data_processor/README.md"]
    end
```

**Data Flow Sequence:**
1. **Startup & Periodic Discovery:** At initialization and every 30 seconds thereafter, the engine queries the `realtimeData` collection for documents where `origin: "calculated"` and `formula > 0` [src/calculations/README.md:11-12](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L11-L12).
2. **Cycle Execution:** On every cycle (governed by `periodOfCalculation`) [src/calculations/calculations.go:53](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L53), the engine fetches the current `value` and `invalid` status of all required parcel IDs (`_id`) [src/calculations/README.md:13](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L13).
3. **Evaluation:** The engine executes the formula function mapped by the formula code against the parcel slice (`v []float64`, `inv []bool`) [src/calculations/formulas.go:35-46](https://github.com/riclolsen/json-scada/blob/master/src/calculations/formulas.go#L35-L46).
4. **Change Detection & Output:** A result is written back to MongoDB *only* when the output differs from the previously written `sourceDataUpdate` structure (`valueAtSource`, `invalidAtSource`, `transientAtSource`) [src/calculations/README.md:13](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L13).
5. **Downstream Processing:** The `cs_data_processor` consumes the updated `sourceDataUpdate`, applying engineering unit conversions (`kconv1`, `kconv2`), limit checking, alarm evaluation, and historian logging [src/calculations/README.md:14](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L14).

Sources:
- [src/calculations/calculations.go:48-54](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L48-L54)
- [src/calculations/README.md:3-17](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L3-L17)
- [src/calculations/formulas.go:35-46](https://github.com/riclolsen/json-scada/blob/master/src/calculations/formulas.go#L35-L46)

---

## 2. Configuration and Redundancy Integration

The calculations service reads its primary runtime settings from the central JSON configuration file (`../conf/json-scada.json`) [src/calculations/calculations.go:43-67](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L43-L67) and manages multi-instance deployment states via the MongoDB `processInstances` collection [src/calculations/calculations.go:106-116](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L106-L116).

### Configuration Struct (`config`)
The configuration parser extracts MongoDB connectivity parameters and TLS security settings [src/calculations/calculations.go:56-67](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L56-L67):
- `NodeName`: Identifies the host node.
- `MongoConnectionString`: MongoDB URI string (automatically appended with TLS parameters if certificate paths are specified) [src/calculations/calculations.go:146-166](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L146-L166).
- `MongoDatabaseName`: Target database name.

### Redundancy State Machine

```mermaid
graph TD
    subgraph "Redundancy Lifecycle"
        S1["readConfigFile() src/calculations/calculations.go"] --> S2["mongoConnect() src/calculations/calculations.go"]
        S2 --> S3["Query processInstances Collection src/calculations/calculations.go"]
        S3 --> S4{"Is Active Node? src/calculations/README.md"}
        S4 -- "Yes (isActive = true)" --> S5["Evaluate Formulas and Write sourceDataUpdate src/calculations/README.md"]
        S4 -- "No (isActive = false)" --> S6["Bypass DB Writes (Standby Mode) src/calculations/calculations.go"]
    end
```

To support High Availability, redundancy is managed through the `processInstances` collection [src/calculations/README.md:17](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L17). Only the designated active node processes and writes calculations [src/calculations/README.md:17](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L17). If `isActive` evaluates to `false`, calculation cycles execute in memory, but database persistence is suspended [src/calculations/calculations.go:54](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L54).

Sources:
- [src/calculations/calculations.go:43-67](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L43-L67), [src/calculations/calculations.go:106-167](https://github.com/riclolsen/json-scada/blob/master/src/calculations/calculations.go#L106-L167)
- [src/calculations/README.md:17](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L17)

---

## 3. Formula Catalog and Execution Engine

Formulas are compiled directly into the Go binary inside `src/calculations/formulas.go` [src/calculations/AGENTS.md:13](https://github.com/riclolsen/json-scada/blob/master/src/calculations/AGENTS.md#L13). Every formula code represents a strict contract shared with the project documentation and the Model Context Protocol (MCP) assistant catalog (`src/mcp-json-scada-db/src/jsonscada/calculations.ts`) [src/calculations/AGENTS.md:17](https://github.com/riclolsen/json-scada/blob/master/src/calculations/AGENTS.md#L17).

### Structure of a Calculated Point
A calculated point is a standard `realtimeData document` configured with [src/calculations/README.md:21-27](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L21-L27):
- `origin`: `"calculated"`
- `formula`: Integer code corresponding to a formula definition.
- `parcels`: Array of integer point keys (`_id`) ordered by formula parameter position (`P1`, `P2`, ...).
- `type`: `"analog"` for numeric results, `"digital"` for binary results (`0` or `1`).

```json
{
  "_id": 6240,
  "description": "KNH2~TL1 KYU2 230kV~Apparent Power-Calc",
  "formula": 3,
  "group1": "KNH2",
  "group2": "TL1 KYU2 230kV",
  "origin": "calculated",
  "parcels": [28973, 28974],
  "value": 118.39308345399448
}
```

Sources: [src/calculations/README.md:31-44](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L31-L44)

### Core Formula Rules & Error Handling
1. **Parcel Count Validation:** The number of provided parcels must match the formula's requirements (`exact`, `min`, or range). Unmatched formulas are skipped and logged [src/calculations/README.md:48](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L48).
2. **Missing Parcels:** A parcel key that does not exist in the database defaults to a value of `0` with an `invalid` flag (`true`) [src/calculations/README.md:49](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L49).
3. **Quality Propagation:** Unless specified otherwise, formula quality is governed by `anyInvalid(inv)`, meaning the output is flagged invalid if *any* input parcel is invalid [src/calculations/README.md:57](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L57).
4. **Mathematical Safety:** Undefined operations (e.g., division by zero, square root of negative numbers, or invalid power factors) safely coerce results to `0` with the `invalid` flag set to `true` [src/calculations/README.md:51](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L51), [src/calculations/AGENTS.md:16](https://github.com/riclolsen/json-scada/blob/master/src/calculations/AGENTS.md#L16).
5. **Custom User Formulas:** Formula codes `>= 100000` are reserved for custom change-stream processors (`cs_custom_processor`) and are systematically ignored by the cyclic engine [src/calculations/README.md:7](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L7), [src/calculations/formulas.go:32-33](https://github.com/riclolsen/json-scada/blob/master/src/calculations/formulas.go#L32-L33).

### Common Formula Reference
| Code | Name | Expression / Logic | Parcels | Result Type |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Current from P, Q, and Voltage | `(1000/sqrt(3)) * sqrt(P1^2 + P2^2) / P3` | Exactly 3 | Analog |
| **2** | Power Factor | `P1 / sqrt(P1^2 + P2^2)` | Exactly 2 | Analog |
| **3** | Apparent Power from P and Q | `sqrt(P1^2 + P2^2)` | Exactly 2 | Analog |
| **4** | Sum | `P1 + P2 + ... + Pn` | 1 or more | Analog |
| **5** | Square Root | `sqrt(P1)` | Exactly 1 | Analog |
| **6** | Logical AND | `1 if every parcel != 0, else 0` | 1 or more | Digital |
| **7** | Logical OR | `1 if any parcel != 0, else 0` | 1 or more | Digital |
| **8** | Timer (Unix Time) | Current Unix timestamp in seconds | 0 (Ignored) | Analog |
| **50** | Choice of Valid Parcel (Backup) | Value of first valid parcel (`P1` if all invalid) | 1 or more | Any |

Sources:
- [src/calculations/README.md:19-87](https://github.com/riclolsen/json-scada/blob/master/src/calculations/README.md#L19-L87)
- [src/calculations/formulas.go:32-233](https://github.com/riclolsen/json-scada/blob/master/src/calculations/formulas.go#L32-L233)
- [src/calculations/AGENTS.md:16-20](https://github.com/riclolsen/json-scada/blob/master/src/calculations/AGENTS.md#L16-L20)

---

## 4. Testing and Verification

The calculations package includes robust unit testing covering parcel count boundaries, mathematical correctness, edge cases (NaN and infinity propagation), and regression suites [src/calculations/formulas_test.go:1-80](https://github.com/riclolsen/json-scada/blob/master/src/calculations/formulas_test.go#L1-L80).

To verify the engine locally:
```bash
cd src/calculations
go test -v ./...
```

Sources: [.github/workflows/calculations-go.yml:25-39](https://github.com/riclolsen/json-scada/blob/master/.github/workflows/calculations-go.yml#L25-L39)

The test suite ensures strict parity between Go evaluation functions (`src/calculations/formulas.go`) and the MCP AI assistant definitions (`src/mcp-json-scada-db/src/jsonscada/calculations.ts`) [src/calculations/AGENTS.md:31](https://github.com/riclolsen/json-scada/blob/master/src/calculations/AGENTS.md#L31).

Sources:
- [src/calculations/formulas_test.go:1-80](https://github.com/riclolsen/json-scada/blob/master/src/calculations/formulas_test.go#L1-L80)
- [src/calculations/AGENTS.md:27-31](https://github.com/riclolsen/json-scada/blob/master/src/calculations/AGENTS.md#L27-L31)

---
