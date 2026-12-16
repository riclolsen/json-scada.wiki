# SAGE Engine Internals

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md)
- [src/AdminUI/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/AGENTS.md)
- [src/AdminUI/package.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json)
- [src/AdminUI/src/components/AlarmsViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue)
- [src/AdminUI/src/components/CimEmsTab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/CimEmsTab.vue)
- [src/AdminUI/src/components/CustomDevelopmentsPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/CustomDevelopmentsPage.vue)
- [src/AdminUI/src/components/DisplayViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue)
- [src/AdminUI/src/components/EventsViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue)
- [src/AdminUI/src/components/PlcProgramsPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/PlcProgramsPage.vue)
- [src/AdminUI/src/components/SVGPreviewPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SVGPreviewPage.vue)
- [src/AdminUI/src/components/SecEventsViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SecEventsViewerPage.vue)
- [src/AdminUI/src/components/TabularViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue)
- [src/AdminUI/src/components/TrendViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TrendViewerPage.vue)
- [src/AdminUI/src/lib/sage/previewScripts.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/previewScripts.js)
- [src/AdminUI/src/lib/sage/sageAlarmBox.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js)
- [src/AdminUI/src/lib/sage/sageCharts.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageCharts.js)
- [src/AdminUI/src/lib/sage/sageColors.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageColors.js)
- [src/AdminUI/src/lib/sage/sageEngine.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js)
- [src/AdminUI/src/lib/sage/sageVega.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageVega.js)
- [src/AdminUI/tools/benchmark-display.mjs](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/tools/benchmark-display.mjs)

</details>



This page details the implementation, architecture, data flow, key classes, and execution model of the `SageEngine` inside the JSON-SCADA web administrative interface (`AdminUI`). The engine serves as the native JavaScript core responsible for parsing SAGE/Inkscape-tagged SVG screens, managing real-time data bindings, driving SVG element animations, rendering embedded alarm boxes and charts, supporting historical Time Machine replay, and executing sandboxed scripts via QuickJS.

---

## 1. Core Architecture and Parsing (`SageEngine`)

The `SageEngine` class is defined in `src/AdminUI/src/lib/sage/sageEngine.js` [src/AdminUI/src/lib/sage/sageEngine.js:74-2044](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L74-L2044). It acts as the controller for SVG synoptic displays rendered within the Display Viewer (`src/AdminUI/src/components/DisplayViewerPage.vue`) [src/AdminUI/src/components/DisplayViewerPage.vue:1-151](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue#L1-L151) and preview overlays (`src/AdminUI/src/components/SVGPreviewPage.vue`) [src/AdminUI/src/components/SVGPreviewPage.vue:1-56](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SVGPreviewPage.vue#L1-L56).

When a screen is loaded, the engine fetches the SVG source, parses XML nodes, extracts Inkscape label attributes (`inkscape:label`) containing tag and animation definitions, aggregates referenced point keys, and initializes polling loops through the shared OPC client (`src/AdminUI/src/lib/opcClient`) [src/AdminUI/src/lib/sage/sageEngine.js:16-133](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L16-L133).

### Diagram: SAGE Engine Initialization & Parsing Pipeline
```mermaid
graph TD
    subgraph Natural Language Space
        A["Load SVG Display File"] --> B["Parse Inkscape Tags"]
        B --> C["Extract Point Bindings"]
        C --> D["Poll Realtime OPC Data"]
    end
    subgraph Code Entity Space
        A --> E["loadScreen() in src/AdminUI/src/lib/sage/sageEngine.js"]
        E --> F["parseInkscapeLabels()"]
        F --> G["bindings Map Collection"]
        G --> H["opc.readPoints() in src/AdminUI/src/lib/opcClient"]
    end
```
*Sources: [src/AdminUI/src/lib/sage/sageEngine.js:74-133](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L74-L133), `src/AdminUI/src/lib/opcClient`*

---

## 2. Data Binding and Path Evaluation (`!JSON`, `!STR`, `$J`, `$S`)

The engine resolves dynamic values using specialized prefix protocols embedded within element labels:

*   **JSON Path Expressions (`!JSON` / `$J`)**: Extracts structured members from a point's `valueJson` payload. Syntax is parsed via `src/AdminUI/src/lib/sage/sageJson.js` and mirrored in the MCP server `src/mcp-json-scada-db/src/jsonscada/json-path.ts` [src/AdminUI/src/lib/sage/sageEngine.js:24-106](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L24-L106).
*   **String Selector Expressions (`!STR` / `$S`)**: Extracts segments from a point's `valueString` property. Parsed via `src/AdminUI/src/lib/sage/sageStr.js` and mirrored in `src/mcp-json-scada-db/src/jsonscada/str-select.ts` [src/AdminUI/src/lib/sage/sageEngine.js:25-106](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L25-L106).

```javascript
// Example script API context setup for tag access inside SageEngine
this._V = proxy((st) => (st ? st.value : 0))
this._$J = (t, path) => this.getJson(t, path)
this._$S = (t, sel) => this.getStr(t, sel)
```
*Sources: [src/AdminUI/src/lib/sage/sageEngine.js:138-166](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L138-L166), [src/AdminUI/src/lib/sage/sageJson.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageJson.js), [src/AdminUI/src/lib/sage/sageStr.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageStr.js)*

---

## 3. Animation and Visualization Subsystems

`SageEngine` mutates SVG DOM attributes based on realtime updates. It handles color interpolation, scaling bars, rotation transforms, opacities, and SMIL animations [src/AdminUI/src/lib/sage/sageEngine.js:39-72](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L39-L72).

### Animation Functions and Chart Integrations

| Subsystem | Source Module | Role & Implementation |
| :--- | :--- | :--- |
| **Color Mixing** | `src/AdminUI/src/lib/sage/sageEngine.js` | Linear RGB interpolation (`rgbMix`) for smooth state transitions [src/AdminUI/src/lib/sage/sageEngine.js:59-72](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L59-L72) |
| **SMIL Helper** | `src/AdminUI/src/lib/sage/sageEngine.js` | Dynamic `<animate>` tag injection and removal (`animateEl`, `removeAnimateEl`) [src/AdminUI/src/lib/sage/sageEngine.js:40-57](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L40-L57) |
| **Charts & Radar** | `src/AdminUI/src/lib/sage/sageCharts.js` | Radar and arc chart initialization and rendering (`initRadarChart`, `drawRadar`, `initArcChart`, `drawArc`) [src/AdminUI/src/lib/sage/sageEngine.js:20](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L20) |
| **Vega Integration** | `src/AdminUI/src/lib/sage/sageVega.js` | Embedded declarative Vega and Vega-Lite charts [src/AdminUI/package.json:17-18](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L17-L18) |

### Diagram: Animation and Visualization Code Mapping
```mermaid
graph TD
    subgraph Natural Language Space
        I["Color Transition"] --> J["Linear RGB Mix"]
        K["Vector Animation"] --> L["SMIL Element Injection"]
        M["Statistical Charting"] --> N["Radar and Arc Rendering"]
    end
    subgraph Code Entity Space
        I --> O["rgbMix() in src/AdminUI/src/lib/sage/sageEngine.js"]
        K --> P["animateEl() in src/AdminUI/src/lib/sage/sageEngine.js"]
        M --> Q["drawRadar() in src/AdminUI/src/lib/sage/sageCharts.js"]
    end
```
*Sources: [src/AdminUI/src/lib/sage/sageEngine.js:40-72](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L40-L72), [src/AdminUI/src/lib/sage/sageCharts.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageCharts.js), [src/AdminUI/src/lib/sage/sageVega.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageVega.js)*

---

## 4. Specialized UI Components (`AlarmBoxPanel`)

The embedded alarm box component (`AlarmBoxPanel`) is implemented in `src/AdminUI/src/lib/sage/sageAlarmBox.js` [src/AdminUI/src/lib/sage/sageAlarmBox.js:27-124](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L27-L124). It displays the current substation's alarmed points in a compact overlay anchored at the top-right corner of the Display Viewer [src/AdminUI/src/lib/sage/sageAlarmBox.js:1-13](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L1-L13).

*   **Hover Expansion**: Collapses to ~42px height (`COLLAPSED_PX`) and expands on mouseover to ~150px (`EXPANDED_PX`) [src/AdminUI/src/lib/sage/sageAlarmBox.js:24-67](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L24-L67).
*   **Click Interactivity**: Rows listen for click events, resolving point keys to trigger `onOpenPoint` inspection dialogs [src/AdminUI/src/lib/sage/sageAlarmBox.js:100-105](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L100-L105).

```javascript
// AlarmBoxPanel container initialization excerpt
Object.assign(box.style, {
  position: this.host ? 'absolute' : 'fixed',
  top: '0px',
  right: '0px',
  zIndex: '1010',
  width: ALARM_BOX_WIDTH_PX + 'px',
  maxHeight: COLLAPSED_PX + 'px',
  overflowY: 'auto',
  background: this.cfg.ScreenViewer_AlmBoxGridColor || 'whitesmoke',
  transition: 'max-height 0.15s ease',
})
```
*Sources: [src/AdminUI/src/lib/sage/sageAlarmBox.js:27-73](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L27-L73), [src/AdminUI/src/lib/sage/sageEngine.js:95-99](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L95-L99)*

---

## 5. Time Machine Replay and QuickJS Script Sandbox

### Time Machine Replay
`SageEngine` supports historical data replay via `this.timeMachine` and `this.tmTime` flags [src/AdminUI/src/lib/sage/sageEngine.js:124-125](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L124-L125). When active, realtime WebSocket polling is suspended, and the engine queries historical time-series slices to drive screen animations at past timestamps.

### QuickJS Script Sandbox
Screen-authored scripts and `!EVAL` expressions execute inside a secured ECMAScript runtime environment powered by QuickJS WebAssembly bindings (`@jitl/quickjs-singlefile-browser-release-sync` and `quickjs-emscripten-core`) [src/AdminUI/package.json:11-15](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L11-L15). This sandboxes arbitrary user-written display logic, ensuring safe evaluation without exposing the host browser DOM directly to untrusted screen code.

*Sources: [src/AdminUI/src/lib/sage/sageEngine.js:124-133](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L124-L133), [src/AdminUI/package.json:11-15](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L11-L15)*

---
