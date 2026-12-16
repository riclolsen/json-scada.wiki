# SVG Symbol Libraries and Animation Examples

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [conf-templates/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/conf-templates/AGENTS.md)
- [conf-templates/scada_anim_01_signals.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_01_signals.svg)
- [conf-templates/scada_anim_02_motion.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_02_motion.svg)
- [conf-templates/scada_anim_03_data.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_03_data.svg)
- [conf-templates/scada_anim_04_charts.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_04_charts.svg)
- [conf-templates/scada_anim_05_actions.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_05_actions.svg)
- [conf-templates/scada_anim_06_views.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_06_views.svg)
- [conf-templates/scada_lib_building.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_building.svg)
- [conf-templates/scada_lib_electrical.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_electrical.svg)
- [conf-templates/scada_lib_floor_plan.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_floor_plan.svg)
- [conf-templates/scada_lib_industry.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_industry.svg)
- [conf-templates/scada_lib_oil_gas.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_oil_gas.svg)
- [conf-templates/scada_lib_pid.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_pid.svg)
- [conf-templates/scada_lib_solar.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_solar.svg)
- [conf-templates/scada_lib_water.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_water.svg)
- [conf-templates/scada_lib_wind.svg](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_wind.svg)
- [svg/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md)
- [svg/opcua2_complex_data.svg](https://github.com/riclolsen/json-scada/blob/master/svg/opcua2_complex_data.svg)
- [svg/scada_anim_01_signals.svg](https://github.com/riclolsen/json-scada/blob/master/svg/scada_anim_01_signals.svg)

</details>



## Purpose and Scope

This page catalogs the prebuilt SVG symbol libraries (`scada_lib_*.svg`) and interactive tutorial screens (`scada_anim_*.svg`) located in the `svg/` and `conf-templates/` directories. It details how inline JSON metadata embedded in `inkscape:label` attributes drives real-time visualization, animation, and interaction in the JSON-SCADA web interface via the SAGE display rendering engine.

Sources: [svg/AGENTS.md:1-45](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md#L1-L45), [conf-templates/AGENTS.md:1-43](https://github.com/riclolsen/json-scada/blob/master/conf-templates/AGENTS.md#L1-L43)

---

## 1. SVG Symbol Libraries Catalog

JSON-SCADA provides nine standardized symbol sheet displays (`scada_lib_*.svg`) designed for direct cloning or modular reuse in custom synoptic screens. Each sheet encapsulates domain-specific industrial components with self-contained artwork groups and clone mappings (`%n`, `%m`).

The available libraries include:
*   **P&ID (`scada_lib_pid.svg`)**: Process and instrumentation diagrams (vessels, heat exchangers, generic valves).
*   **Electrical (`scada_lib_electrical.svg`)**: Electrical substations, breakers, transformers, and busbars.
*   **Water (`scada_lib_water.svg`)**: Water treatment components, pumps, tanks, and flow meters.
*   **Wind (`scada_lib_wind.svg`)**: Wind turbine generators, anemometers, and nacelle indicators.
*   **Solar (`scada_lib_solar.svg`)**: Photovoltaic arrays, inverters, and tracking mechanisms.
*   **Oil & Gas (`scada_lib_oil_gas.svg`)**: Pumpjacks, pipelines, separators, and wellhead instrumentation.
*   **Industry (`scada_lib_industry.svg`)**: Conveyors, robotic cells, and manufacturing units.
*   **Building (`scada_lib_building.svg`)**: HVAC dampers, air handling units, and room sensors.
*   **Floor Plan (`scada_lib_floor_plan.svg`)**: Architectural swing doors, security access points, and spatial indicators.

Each symbol group utilizes `inkscape:label` clone mapping to bind generic placeholders (such as `%n` for digital status or `%m` for analog metrics) to real database tags (e.g., `P102.RUNNING` or `TK101.LEVEL`).

```mermaid
graph TD
    A["scada_lib_oil_gas.svg"] --> B["card-oil_gas-pumpjack"]
    B --> C["oil_gas-pumpjack group"]
    C --> D["inkscape:label clone map: %n=P102.RUNning"]
    D --> E["color attribute binder"]
    E --> F["Script evaluation: $W.Animate()"]
```

Sources: [conf-templates/scada_lib_oil_gas.svg:1-53](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_oil_gas.svg#L1-L53), [conf-templates/scada_lib_floor_plan.svg:1-55](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_floor_plan.svg#L1-L55)

---

## 2. Animation Lab Tutorial Screens

The six `scada_anim_*.svg` tutorial displays provide a step-by-step interactive reference guide for SVG SCADA authoring capabilities. They are accessible directly from the HMI viewer navigation header.

### Lesson 01: Read a Signal (`scada_anim_01_signals.svg`)
Demonstrates scalar numeric formatting (`%.2f`), directional indicator formatting (`r^ %.1f`), digital state color mappings, and multi-state text parsing.
*   **Key bindings:** `get`, `color`
*   **Sample tags:** `U1-MTWT`, `_System.Conn.IEC104DEMO.Status`

### Lesson 02: Move a Shape (`scada_anim_02_motion.svg`)
Covers vertical/horizontal level bars (`bar`), opacity fading (`opac`), and rotating pointer transformations mapped to scalar power ranges.
*   **Key bindings:** `bar`, `opac`, scale transformations

### Lesson 03: Reuse Data (`scada_anim_03_data.svg`)
Explores parameterized faceplate templating using `clone` maps (`%n`, `%m`) and binding duplication (`#copy_xsac_from`).
*   **Key bindings:** `clone`, `map`, `get`

### Lesson 04: Explore Charts (`scada_anim_04_charts.svg`)
Demonstrates ring gauges (`#arc`), multi-axis radar charts (`#radar`), and rolling real-time trend views (`istag=1`).
*   **Key bindings:** `open` (with `istag: 1`), `set` (with `#arc` and `#radar`)

### Lesson 05: Add Interaction (`scada_anim_05_actions.svg`)
Covers live tooltips using `!EVAL`, `$S()`, and `$J()` expressions, point access dialog triggers (`popup`), and click-event behaviors (`block`, `notrace`).
*   **Key bindings:** `tooltips`, `popup`

### Lesson 06: Connect Views (`scada_anim_06_views.svg`)
Shows hover preview windows, embedded local iframes via `#foreign_object`, external web sources (e.g., Foto-Webcam Innsbruck), and station alarm scoping filters.
*   **Key bindings:** `open` (popup), `set` (`#foreign_object`, `#set_filter`)

```mermaid
graph TD
    A["scada_anim_01_signals.svg"] -->|Navigation Link| B["scada_anim_02_motion.svg"]
    B -->|Navigation Link| C["scada_anim_03_data.svg"]
    C -->|Navigation Link| D["scada_anim_04_charts.svg"]
    D -->|Navigation Link| E["scada_anim_05_actions.svg"]
    E -->|Navigation Link| F["scada_anim_06_views.svg"]
```

Sources: [conf-templates/scada_anim_01_signals.svg:1-62](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_01_signals.svg#L1-L62), [conf-templates/scada_anim_02_motion.svg:1-74](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_02_motion.svg#L1-L74), [conf-templates/scada_anim_03_data.svg:1-59](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_03_data.svg#L1-L59), [conf-templates/scada_anim_04_charts.svg:1-67](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_04_charts.svg#L1-L67), [conf-templates/scada_anim_05_actions.svg:1-60](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_05_actions.svg#L1-L60), [conf-templates/scada_anim_06_views.svg:1-65](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_anim_06_views.svg#L1-L65)

---

## 3. Binding Mechanism and JSON Metadata

All dynamic behaviors and data bindings within JSON-SCADA SVGs are stored as HTML-escaped JSON strings inside `inkscape:label` attributes on group (`<g>`), path, rect, circle, or text elements.

### Metadata Syntax and Attributes
*   `attr`: Specifies the animation or interaction type (e.g., `"get"`, `"color"`, `"bar"`, `"clone"`, `"tooltips"`, `"open"`, `"set"`).
*   `tag`: Identifies the target data point in the JSON-SCADA database (supports tag names, connection paths, or `$J()` / `$S()` JSON member selectors).
*   `param` / `list`: Provides conditional threshold arrays, color hex codes, or script execution blocks.

For complex data structures (such as OPC UA arrays or matrices), `!JSON` and `!STR` operators parse nested JSON payloads via JSONPath selectors evaluated inside QuickJS or browser-side evaluation contexts.

```svg
<g id="card1" inkscape:label="{&quot;attr&quot;:&quot;tooltips&quot;,&quot;param&quot;:[&quot;OPCUA2;ns=1;s=Matrix&quot;,&quot;valueJson: [[1,2,3],[4,5,6],[7,8,9]]&quot;]}">
  <rect x="70" y="192" width="36" height="36" rx="6" fill="#dbeafe" inkscape:label="{&quot;attr&quot;:&quot;color&quot;,&quot;tag&quot;:&quot;!JSON OPCUA2;ns=1;s=Matrix $[0][0]&quot;,&quot;list&quot;:[{...}]}"/>
</g>
```

Sources: [svg/AGENTS.md:1-45](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md#L1-L45), [svg/opcua2_complex_data.svg:1-25](https://github.com/riclolsen/json-scada/blob/master/svg/opcua2_complex_data.svg#L1-L25)

---

## 4. Runtime Integration and Code Space Bridge

The following diagrams illustrate how user interactions in the SVG viewport translate into runtime execution across backend parsers (`src/mcp-json-scada-db/tools/displays.ts`) and frontend display viewers (`AdminUI lib/sage/`).

```mermaid
graph TD
    ClientBrowser["Client Browser SVG Viewport"] -->|WebSocket / HTTP Request| ServerRealtimeAuth["src/server_realtime_auth"]
    ServerRealtimeAuth -->|Read Display File| SAGEEngine["AdminUI lib/sage/ Display Viewer"]
    SAGEEngine -->|Parse inkscape:label Metadata| DisplayParser["src/mcp-json-scada-db/tools/displays.ts"]
    DisplayParser -->|Extract Bound Tags & JSON Schema| MongoDB["realtimeData Collection"]
```

```mermaid
graph TD
    SVGFile["svg/*.svg & conf-templates/*.svg"] -->|HTML Escaped JSON| InkscapeLabel["inkscape:label Attribute"]
    InkscapeLabel -->|Tag Binding & Clone Map| QuickJSSandbox["QuickJS Script Sandbox / Evaluation Context"]
    QuickJSSandbox -->|Execute Animation Script| DOMUpdate["DOM Element Transformation"]
```

Sources: [svg/AGENTS.md:1-45](https://github.com/riclolsen/json-scada/blob/master/svg/AGENTS.md#L1-L45), [conf-templates/scada_lib_oil_gas.svg:45-55](https://github.com/riclolsen/json-scada/blob/master/conf-templates/scada_lib_oil_gas.svg#L45-L55)

---
