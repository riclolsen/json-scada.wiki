# SVG Synoptic Displays and SAGE Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/svg-scada/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/svg-scada/SKILL.md)
- [conf-templates/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/conf-templates/AGENTS.md)
- [conf-templates/scada_anim_01_signals.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_01_signals.svg)
- [conf-templates/scada_anim_02_motion.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_02_motion.svg)
- [conf-templates/scada_anim_03_data.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_03_data.svg)
- [conf-templates/scada_anim_04_charts.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_04_charts.svg)
- [conf-templates/scada_anim_05_actions.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_05_actions.svg)
- [conf-templates/scada_anim_06_views.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_06_views.svg)
- [src/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md)
- [src/AdminUI/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/AGENTS.md)
- [src/AdminUI/package.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json)
- [src/AdminUI/src/components/SVGPreviewPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SVGPreviewPage.vue)
- [src/AdminUI/src/lib/sage/previewScripts.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/previewScripts.js)
- [src/AdminUI/src/lib/sage/sageEngine.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js)
- [src/custom-developments/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/AGENTS.md)
- [src/custom-developments/README.md](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md)
- [src/iec61131-go/examples/level_control/project.json](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/project.json)
- [src/mcp-json-scada-db/src/jsonscada/custom-dev.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/custom-dev.ts)
- [src/mcp-json-scada-db/src/tools/custom-dev.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/custom-dev.ts)
- [src/svg-display-editor/README.md](https://github.com/riclolsen/json-scada/blob/master/src/svg-display-editor/README.md)
- [svg/.agents/skills/svg-scada/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/svg/.agents/skills/svg-scada/SKILL.md)
- [svg/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md)
- [svg/kor1-PergolaGrid.svg](https://github.com/riclolsen/json-scada/blob/master/svg/kor1-PergolaGrid.svg)
- [svg/opcua2_complex_data.svg](https://github.com/riclolsen/json-scada/blob/master/svg/opcua2_complex_data.svg)
- [svg/scada_anim_01_signals.svg](https://github.com/riclolsen/json-scada/blob/master/svg/scada_anim_01_signals.svg)

</details>



## Purpose and Scope

The JSON-SCADA platform utilizes Scalable Vector Graphics (SVG) combined with the custom **SAGE** (SVG Animation and Graphics Engine) display engine for real-time HMI synoptic visualization. Screen authoring is performed primarily via vector graphics editors like Inkscape, embedding strict, HTML-escaped JSON configuration dictionaries into the `inkscape:label` attribute of SVG elements [src/svg-display-editor/README.md:1-38](https://github.com/riclolsen/json-scada/blob/master/src/svg-display-editor/README.md#L1-L38) [svg/.agents/skills/svg-scada/SKILL.md:10-20](https://github.com/riclolsen/json-scada/blob/master/svg/.agents/skills/svg-scada/SKILL.md#L10-L20).

This page serves as a high-level parent overview of the visualization ecosystem. For deep technical reference, refer to the child pages:
- [SAGE Engine Internals](/riclolsen/json-scada/wiki/SAGE-Engine-Internals) — Details on `SageEngine` parsing, bindings, animations, alarm boxes, Vega charts, time machine replay, and the QuickJS script sandbox.
- [SVG Symbol Libraries and Animation Examples](/riclolsen/json-scada/wiki/SVG-Symbol-Libraries-and-Animation-Examples) — Catalog of configuration templates, symbol libraries (`svg/`), and tutorial screens (`scada_anim_*`).
- [Realtime OPC Client API for Displays](/riclolsen/json-scada/wiki/Realtime-OPC-Client-API-for-Displays) — Documentation for `opcClient.js` read/write APIs, point info dialogs, and display preview systems.

```mermaid
graph TD
    Inkscape["Inkscape Editor"] -->|Embeds JSON| SVGFile["SVG Display File (.svg)"]
    SVGFile -->|Loaded by| SageEngine["SageEngine (AdminUI/lib/sage/sageEngine.js)"]
    SageEngine -->|Queries Tags via| OpcClient["opcClient.js"]
    OpcClient -->|WebSocket| RealtimeServer["server_realtime_auth"]
    RealtimeServer -->|Change Stream| RealtimeData["MongoDB realtimeData"]

    subgraph "Natural Language Space"
        User["Operator / Engineer"]
        Authoring["Synoptic Authoring"]
    end

    subgraph "Code Entity Space"
        SageEngine
        OpcClient
        RealtimeServer
    end

    User --> Authoring
    Authoring --> Inkscape
```
Sources: [src/svg-display-editor/README.md:1-38](https://github.com/riclolsen/json-scada/blob/master/src/svg-display-editor/README.md#L1-L38), [svg/.agents/skills/svg-scada/SKILL.md:10-20](https://github.com/riclolsen/json-scada/blob/master/svg/.agents/skills/svg-scada/SKILL.md#L10-L20), [src/AdminUI/src/lib/sage/sageEngine.js:16-134](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L16-L134)

---

## 10.1 SAGE Engine Internals

The runtime visualization engine (`SageEngine`) runs natively inside the Vue.js AdminUI SPA (`src/AdminUI/src/lib/sage/sageEngine.js`) [src/AdminUI/AGENTS.md:28-30](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/AGENTS.md#L28-L30), [src/AdminUI/src/lib/sage/sageEngine.js:74-134](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L74-L134). It parses Inkscape-tagged SVG elements, compiles tag references and selectors (`!JSON`, `!STR`), tracks real-time point subscriptions via `opcClient`, and handles dynamic graphical updates such as color changes, bar scaling, rotation, sliding, and text formatting [src/AdminUI/src/lib/sage/sageEngine.js:74-134](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L74-L134).

Advanced capabilities include integrated alarm notification boxes, Vega chart overlays, historical time-machine replay, and QuickJS script sandboxing for customized screen behaviors [src/AdminUI/src/lib/sage/sageEngine.js:1-134](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L1-L134), [src/AdminUI/package.json:11-18](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L11-L18).

For complete technical specifications, architecture diagrams, and script APIs, see [SAGE Engine Internals](/riclolsen/json-scada/wiki/SAGE-Engine-Internals).

Sources: [src/AdminUI/AGENTS.md:28-30](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/AGENTS.md#L28-L30), [src/AdminUI/src/lib/sage/sageEngine.js:1-134](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L1-L134), [src/AdminUI/package.json:11-18](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L11-L18)

---

## 10.2 SVG Symbol Libraries and Animation Examples

JSON-SCADA includes a rich set of pre-built symbol libraries and tutorial displays located in the `svg/` and `conf-templates/` directories [svg/AGENTS.md:21-27](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md#L21-L27), [conf-templates/AGENTS.md:24-25](https://github.com/riclolsen/json-scada/blob/master/conf-templates/AGENTS.md#L24-L25). These include industrial domain graphics covering electrical substations, water treatment, wind/solar generation, oil & gas P&IDs, and the `scada_anim_*` series of interactive animation training screens [svg/AGENTS.md:21-27](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md#L21-L27).

```mermaid
graph TD
    Templates["conf-templates/"] -->|Syncs| SVGRepo["svg/ Symbol Libraries"]
    SVGRepo --> SymbolSheets["scada_lib_*.svg (Symbols)"]
    SVGRepo --> AnimationLabs["scada_anim_*.svg (Tutorials)"]
    SVGRepo --> DomainDisplays["Domain Displays (Electrical, Water, P&ID)"]

    subgraph "Asset Management"
        SymbolSheets
        AnimationLabs
        DomainDisplays
    end
```
Sources: [svg/AGENTS.md:21-27](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md#L21-L27), [conf-templates/AGENTS.md:24-25](https://github.com/riclolsen/json-scada/blob/master/conf-templates/AGENTS.md#L24-L25)

For detailed asset inventories, tag mapping conventions, and layout structures, see [SVG Symbol Libraries and Animation Examples](/riclolsen/json-scada/wiki/SVG-Symbol-Libraries-and-Animation-Examples).

Sources: [svg/AGENTS.md:21-27](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md#L21-L27), [conf-templates/AGENTS.md:24-25](https://github.com/riclolsen/json-scada/blob/master/conf-templates/AGENTS.md#L24-L25)

---

## 10.3 Realtime OPC Client API for Displays

Client-side communication between SVG displays, custom web apps, and the backend infrastructure relies on `opcClient.js` [src/AdminUI/src/lib/sage/sageEngine.js:16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L16). This module manages WebSocket connectivity, authentication persistence via JWT cookies, point subscription pooling, and command execution pipelines.

```mermaid
graph TD
    Viewer["Display Viewer / Custom Page"] -->|Calls API| OpcClient["opcClient.js"]
    OpcClient -->|WebSocket Transport| AuthServer["server_realtime_auth"]
    AuthServer -->|Point State Read/Write| MongoRT["MongoDB realtimeData"]

    subgraph "Runtime Communication"
        Viewer
        OpcClient
        AuthServer
    end
```
Sources: [src/AdminUI/src/lib/sage/sageEngine.js:16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L16), [src/AdminUI/AGENTS.md:22-30](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/AGENTS.md#L22-L30)

For API method signatures, polling intervals, point information dialog handlers, and debugging tools, see [Realtime OPC Client API for Displays](/riclolsen/json-scada/wiki/Realtime-OPC-Client-API-for-Displays).

Sources: [src/AdminUI/src/lib/sage/sageEngine.js:16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L16), [src/AdminUI/AGENTS.md:22-30](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/AGENTS.md#L22-L30)

---
