# Realtime OPC Client API for Displays

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/AdminUI/src/components/PointInfoDialog.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/PointInfoDialog.vue)
- [src/AdminUI/src/lib/opcClient.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js)
- [src/AdminUI/src/lib/sage/sagePreview.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sagePreview.js)
- [src/AdminUI/tools/benchmark-alarms.mjs](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-alarms.mjs)
- [src/AdminUI/tools/benchmark-events.mjs](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-events.mjs)
- [src/AdminUI/tools/benchmark-grid.mjs](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-grid.mjs)
- [src/AdminUI/tools/benchmark-tabular.mjs](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-tabular.mjs)
- [src/custom-developments/advanced_dashboard/src/components/HistoricalDataPlot.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/HistoricalDataPlot.tsx)
- [src/custom-developments/advanced_dashboard/src/components/RealTimeArcGauge.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/RealTimeArcGauge.tsx)
- [src/custom-developments/advanced_dashboard/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts)
- [src/custom-developments/basic_bargraph/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/basic_bargraph/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/src/lib/scadaOpcApi.ts)
- [src/custom-developments/transformer_with_command/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/transformer_with_command/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/lib/scadaOpcApi.ts)

</details>



## Purpose and Scope

This document provides a comprehensive technical reference for the Realtime OPC Client API used across JSON-SCADA web viewers, custom pages, point information dialogs, and automated benchmarking tools. It details the underlying transport mechanism via the `/Invoke/` HTTP endpoint, the JavaScript/TypeScript client libraries (`opcClient.js` and `scadaOpcApi.ts`), point normalization logic, interactive dialog components (`PointInfoDialog.vue`), and the Playwright-based performance testing harness.

---

## Transport Layer and Envelope Protocol

All communication between web clients (such as the native Tabular/Alarms viewers or custom Astro/React dashboards) and the JSON-SCADA server flows through a unified HTTP POST endpoint: `/Invoke/`. The protocol is inspired by the OPC Web-HMI specification and OPC-UA service mappings, adapting standard service codes and data types for SCADA real-time data access.

The low-level communication is managed by `invoke()`, which wraps standard `fetch` calls with an `AbortController` timeout handler:

```javascript
async function invoke(body, timeoutMs = 3000, controller = new AbortController()) {
  const timer = setTimeout(() => controller.abort(), timeoutMs)
  try {
    const resp = await fetch('/Invoke/', {
      method: 'POST',
      signal: controller.signal,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body),
    })
    return await resp.json()
  } finally {
    clearTimeout(timer)
  }
}
```
*Sources: [src/AdminUI/src/lib/opcClient.js:43-56](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L43-L56)*

Responses are validated using `isValidResponse()`, ensuring matching request handles and expected service IDs, while session security is enforced via `checkAccessDenied()`, which triggers authentication redirects when status codes indicate `BadUserAccessDenied`, `BadIdentityTokenInvalid`, or `BadIdentityTokenRejected`.
*Sources: [src/AdminUI/src/lib/opcClient.js:58-83](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L58-L83)*

```mermaid
graph TD
  subgraph "Client Entity Space"
    A["invoke()"] -->|"POST /Invoke/"| B["AbortController Timer"]
  end
  subgraph "Server Transport Space"
    B --> C["server_realtime_auth / opcApi"]
    C --> D["isValidResponse()"]
    D --> E["checkAccessDenied()"]
  end
  subgraph "Data Handling Space"
    E --> F["normalizePoint()"]
  end

  style A fill:#fff,stroke:#000,stroke-width:1px
  style C fill:#fff,stroke:#000,stroke-width:1px
  style F fill:#fff,stroke:#000,stroke-width:1px
```
*Sources: [src/AdminUI/src/lib/opcClient.js:43-83](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L43-L83)*

---

## Core Client Functions and Point Normalization

The `opcClient.js` module provides promise-based functions for querying metadata and process points. For instance, `getGroup1List()` issues an `Extended_RequestUniqueAttributeValues` request targeting `OpcAttributeId.ExtendedGroup1` to retrieve distinct station hierarchies:

```javascript
export async function getGroup1List() {
  const handle = newHandle()
  const req = {
    ServiceId: OpcServiceCode.Extended_RequestUniqueAttributeValues,
    Body: {
      RequestHeader: {
        Timestamp: new Date().toISOString(),
        RequestHandle: handle,
        TimeoutHint: 1500,
        ReturnDiagnostics: 2,
        AuthenticationToken: null,
      },
      AttributeId: OpcAttributeId.ExtendedGroup1,
    },
  }
  const data = await invoke(req, 1500)
  ...
}
```
*Sources: [src/AdminUI/src/lib/opcClient.js:87-117](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L87-L117)*

### Content Filtering and Normalization

When querying points for tabular or alarm viewers, `buildContentFilter()` constructs OPC filter expressions based on station, bay, and alarm state parameters using `OpcFilterOperator.Equals` and `OpcOperand` attributes.
*Sources: [src/AdminUI/src/lib/opcClient.js:121-138](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L121-L138)*

Raw OPC read results are converted into structured viewer records via `normalizePoint()`. This function evaluates value types, quality codes, alarm bitmasks (`Flags`), and out-of-range thresholds:
- **Quality Evaluation**: Marks points with `Flags.FAILED` if quality is not `OpcStatusCodes.Good`.
- **Analog & Digital Formatting**: Formats floating-point numbers with unit suffixes or maps boolean values to `stateTextTrue` / `stateTextFalse`.
- **Qualifier String Construction**: Generates compact qualification markers reflecting priority, alarm latching (`L`), persistent state (`P`), annotations (`A`), disabled alarms (`I`), events (`E`), frozen values (`U`), substitution (`M`), and source timestamp validity (`T`).
*Sources: [src/AdminUI/src/lib/opcClient.js:164-214](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L164-L214)*

```mermaid
graph TD
  subgraph "Client Query Space"
    CF["buildContentFilter()"] --> INV["invoke(ReadRequest)"]
  end
  subgraph "Normalization Space"
    INV --> NP["normalizePoint()"]
    NP --> FL["Flags Bitmask Evaluation"]
    NP --> QS["Qualifier String Generation"]
  end
  subgraph "Viewer Rendering Space"
    FL --> GRD["Virtual Grid / Display"]
    QS --> GRD
  end

  style CF fill:#fff,stroke:#000,stroke-width:1px
  style NP fill:#fff,stroke:#000,stroke-width:1px
  style GRD fill:#fff,stroke:#000,stroke-width:1px
```
*Sources: [src/AdminUI/src/lib/opcClient.js:121-214](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L121-L214)*

---

## Point Info Dialogs and Command Execution

The `PointInfoDialog.vue` component provides operators with detailed point inspection, threshold configuration, annotation management, manual substitution, and command dispatching.

### Key Dialog Features
- **Analog Limit Management**: Handles high and low alarm limits (`HiLimitFields`: `hiLimit`, `hihiLimit`, `hihihiLimit`; `LoLimitFields`: `loLimit`, `loloLimit`, `lololoLimit`) and hysteresis settings, guarded by user permission checks (`userHasRight('enterLimits')`).
- **Annotations and Blocking**: Allows operators to enter blocking annotations (`annotation`) and documental notes (`notes`), verifying that commands are blocked if an active blocking annotation is present.
- **Manual Substitution**: Supports substituting analog values or toggling digital states (`canSubstitute`), writing overrides directly back to the server.
- **Command Dialog Sub-Component**: Integrated command execution dialogs supporting digital, analog, and string commands with confirmation, cooldown timers, and execution tracking (`executeCommand`).

*Sources: [src/AdminUI/src/components/PointInfoDialog.vue:1-104](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/PointInfoDialog.vue#L1-L104)*

```mermaid
graph TD
  subgraph "UI Interaction Space"
    PID["PointInfoDialog.vue"] --> USR["User Action"]
    USR -->|Edit Limits| LMT["HiLimitFields / LoLimitFields"]
    USR -->|Annotate| ANT["Annotation & Notes Check"]
    USR -->|Substitute| SUB["Manual Value Substitution"]
  end
  subgraph "Execution Space"
    USR -->|Trigger Command| CMD["Command Dialog Open"]
    CMD --> EXEC["executeCommand()"]
  end
  subgraph "Transport Space"
    LMT --> INV["opcClient.js Write API"]
    SUB --> INV
    EXEC --> INV
  end

  style PID fill:#fff,stroke:#000,stroke-width:1px
  style CMD fill:#fff,stroke:#000,stroke-width:1px
  style INV fill:#fff,stroke:#000,stroke-width:1px
```
*Sources: [src/AdminUI/src/components/PointInfoDialog.vue:1-104](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/PointInfoDialog.vue#L1-L104), [src/AdminUI/src/lib/opcClient.js:141-152](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L141-L152)*

---

## Custom Page and Dashboard Integrations

Custom developments (such as `advanced_dashboard`, `basic_bargraph`, and `transformer_with_command`) embed SCADA connectivity using TypeScript definitions mirroring the OPC WebHMI protocol (`scadaOpcApi.ts`).

### Protocol Constants and Interfaces
- **`OpcNamespaces`**: Defines namespace indices for MongoDB (`2`) and PostgreSQL (`3`).
- **`OpcAcknowledge`**: Bitmask constants for event and alarm acknowledgment (`AckOneEvent`, `AckPointEvents`, `AckAllAlarms`, `SilenceBeep`).
- **`OpcStatusCodes`**: Complete mapping of OPC-UA standard status codes (`Good`, `BadTimeout`, `BadUserAccessDenied`, etc.).
- **`OpcServiceCode`**: Identifiers for read, write, history read, and metadata requests (`ReadRequest`, `WriteRequest`, `HistoryReadRequest`).
- **`OpcAttributeId`**: Identifiers for node attributes including standard OPC attributes and JSON-SCADA extensions (`ExtendedGroup1`, `ExtendedAlarmEventsAck`, `ExtendedBlockingAnnotation`).

*Sources: [src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts:1-160](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts#L1-L160)*

---

## Benchmarking and Load Testing Harness

To ensure high-performance rendering in virtualized grid viewers (tabular, alarms, events), JSON-SCADA includes a Playwright-based testing harness located in `src/AdminUI/tools/`.

### Benchmark Tooling Architecture
- **`benchmark-grid.mjs`**: Provides the foundational browser automation harness using Playwright Core and Chrome DevTools Protocol (CDP). It measures initial frame paint time (`firstFrameMs`), main thread task duration (`TaskDuration`), initial JavaScript bundle size, and scroll performance (`scrollGrid`).
- **`benchmark-events.mjs`**: Intercepts `/Invoke/` routes to simulate high-throughput event logs and measures response query latencies and rendering intervals.
- **`benchmark-alarms.mjs`**: Mocks alarm list endpoints (`/Invoke/auth/listAlarms`) to benchmark historical vs. active alarm switching, aggregate counts, and grid scrolling.
- **`benchmark-tabular.mjs`**: Simulates 5,000+ point tabular datasets with content filter routing, measuring repeat refreshes, polling updates, and filtering performance.

*Sources: [src/AdminUI/tools/benchmark-grid.mjs:1-77](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-grid.mjs#L1-L77), [src/AdminUI/tools/benchmark-events.mjs:1-59](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-events.mjs#L1-L59), [src/AdminUI/tools/benchmark-alarms.mjs:1-90](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-alarms.mjs#L1-L90), [src/AdminUI/tools/benchmark-tabular.mjs:1-86](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-tabular.mjs#L1-L86)*

```mermaid
graph TD
  subgraph "Test Harness Space"
    BG["benchmark-grid.mjs"] --> PW["Playwright Browser Automation"]
    PW --> CDP["Chrome DevTools Protocol (CDP)"]
  end
  subgraph "Simulation & Interception Space"
    CDP --> BE["benchmark-events.mjs"]
    CDP --> BA["benchmark-alarms.mjs"]
    CDP --> BT["benchmark-tabular.mjs"]
    BE -->|Mock /Invoke/| RT["Route Interceptor"]
    BA -->|Mock /Invoke/| RT
    BT -->|Mock /Invoke/| RT
  end
  subgraph "Metrics Output Space"
    RT --> MET["TaskDuration / firstFrameMs / scrollMs"]
  end

  style BG fill:#fff,stroke:#000,stroke-width:1px
  style PW fill:#fff,stroke:#000,stroke-width:1px
  style RT fill:#fff,stroke:#000,stroke-width:1px
```
*Sources: [src/AdminUI/tools/benchmark-grid.mjs:1-77](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-grid.mjs#L1-L77), [src/AdminUI/tools/benchmark-events.mjs:1-35](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-events.mjs#L1-L35), [src/AdminUI/tools/benchmark-tabular.mjs:1-55](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-tabular.mjs#L1-L55)*

---
