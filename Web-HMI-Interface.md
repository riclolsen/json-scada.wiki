# Web HMI Interface

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/AdminUI/src/components/AlarmsViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue)
- [src/AdminUI/src/components/CimEmsTab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/CimEmsTab.vue)
- [src/AdminUI/src/components/CustomDevelopmentsPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/CustomDevelopmentsPage.vue)
- [src/AdminUI/src/components/DisplayViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue)
- [src/AdminUI/src/components/EventsViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue)
- [src/AdminUI/src/components/PlcProgramsPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/PlcProgramsPage.vue)
- [src/AdminUI/src/components/SecEventsViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SecEventsViewerPage.vue)
- [src/AdminUI/src/components/TabularViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue)
- [src/AdminUI/src/components/TrendViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TrendViewerPage.vue)
- [src/AdminUI/src/components/ViewerToolbar.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/ViewerToolbar.vue)
- [src/AdminUI/src/lib/sage/sageAlarmBox.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js)
- [src/AdminUI/src/lib/viewersConfig.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js)

</details>



The Web HMI Interface of JSON-SCADA provides a suite of high-performance, web-based visualization tools served from the `htdocs` directory (`src/AdminUI/public/` and Vue components under `src/AdminUI/src/components/`). These viewers enable real-time monitoring, alarm management, sequence-of-events (SOE) analysis, trend plotting, curve visualization, and interactive SCADA control via standard web browsers. The system utilizes a reactive data-binding system between SVG graphic elements and the MongoDB `realtimeData` collection, implemented via a modern `SageEngine` rewrite (`src/AdminUI/src/lib/sage/sageEngine.js`).

Sources: [src/AdminUI/src/lib/sage/sageEngine.js:1-15](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L1-L15), [src/AdminUI/src/lib/opcClient.js:1-8](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L1-L8)

---

## HMI Viewers Architecture

The HMI consists of specialized viewers tailored for specific SCADA operations, built using HTML5, CSS3, and Vue 3 / Vuetify, leveraging a custom OPC-inspired JSON API for data acquisition (`src/AdminUI/src/lib/opcClient.js`).

| Viewer | File | Purpose |
| :--- | :--- | :--- |
| **Display Viewer** | `src/AdminUI/src/components/DisplayViewerPage.vue` | Graphical synoptic displays with live SVG animations and "Time Machine" historical replay [src/AdminUI/src/components/DisplayViewerPage.vue:1-128](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue#L1-L128) |
| **Events Viewer** | `src/AdminUI/src/components/EventsViewerPage.vue` | Sequence of Events (SOE) display querying historical and realtime data streams [src/AdminUI/src/components/EventsViewerPage.vue:1-123](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue#L1-L123) |
| **Tabular Viewer** | `src/AdminUI/src/components/TabularViewerPage.vue` | Real-time tag table for general point monitoring [src/AdminUI/src/components/TabularViewerPage.vue:1-128](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L1-L128) |
| **Alarms Viewer** | `src/AdminUI/src/components/AlarmsViewerPage.vue` | Specialized grid mode for active alarm acknowledgment and priority filtering [src/AdminUI/src/components/AlarmsViewerPage.vue:1-127](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue#L1-L127) |
| **Trend / Curves** | `src/AdminUI/src/components/TrendViewerPage.vue` | Historical trend plots and engineering curve analysis launchers [src/AdminUI/src/components/TrendViewerPage.vue:1-86](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TrendViewerPage.vue#L1-L86) |

### Data Flow and Synchronization
The viewers follow a polling-based synchronization model communicating with the `server_realtime_auth` backend service.

1. **Initialization**: The viewer loads viewer configuration defaults (`src/AdminUI/src/lib/viewersConfig.js`) and site-specific overrides.
2. **Tag Registration**: The engine parses the SVG or tag list to identify SCADA attributes and builds query keys [src/AdminUI/src/lib/sage/sageEngine.js:75-132](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L75-L132) [src/AdminUI/src/lib/opcClient.js:88-118](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L88-L118).
3. **Polling**: Data requests are dispatched via `POST /Invoke/` using the appropriate OPC service method [src/AdminUI/src/lib/opcClient.js:43-57](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L43-L57).
4. **Local Cache**: Responses are parsed and stored into local maps including `valueByKey` and `keyByTag` [src/AdminUI/src/lib/sage/sageEngine.js:107-108](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L107-L108).
5. **Animation**: The engine iterates through registered elements and updates SVG properties (fill, stroke, transform, text) [src/AdminUI/src/lib/sage/sageEngine.js:1-14](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L1-L14).

Title: "HMI Data Flow Architecture"
```mermaid
graph TD
    subgraph "Code_Entity_Space_Client_Viewers"
        DisplayViewerPage["DisplayViewerPage.vue"]
        TabularViewerPage["TabularViewerPage.vue"]
        EventsViewerPage["EventsViewerPage.vue"]
        AlarmsViewerPage["AlarmsViewerPage.vue"]
        TrendViewerPage["TrendViewerPage.vue"]
    end

    subgraph "Code_Entity_Space_Core_Engine"
        SageEngine["SageEngine sageEngine.js"]
        opcClient["opcClient opcClient.js"]
    end

    subgraph "Natural_Language_Space_Backend"
        realtimeData["MongoDB realtimeData Collection"]
        server_realtime_auth["server_realtime_auth Service"]
    end

    DisplayViewerPage --> SageEngine
    TabularViewerPage --> opcClient
    EventsViewerPage --> opcClient
    AlarmsViewerPage --> opcClient
    TrendViewerPage --> opcClient
    SageEngine --> opcClient
    opcClient --> server_realtime_auth
    server_realtime_auth --> realtimeData
```

Sources: [src/AdminUI/src/lib/opcClient.js:43-118](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/opcClient.js#L43-L118), [src/AdminUI/src/components/DisplayViewerPage.vue:1-128](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue#L1-L128), [src/AdminUI/src/components/TabularViewerPage.vue:1-128](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L1-L128), [src/AdminUI/src/components/EventsViewerPage.vue:1-123](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue#L1-L123), [src/AdminUI/src/components/AlarmsViewerPage.vue:1-127](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue#L1-L127), [src/AdminUI/src/components/TrendViewerPage.vue:1-86](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TrendViewerPage.vue#L1-L86)

---

## The Animation Engine and Visualization Modules

JSON-SCADA relies on the `SageEngine` class (`src/AdminUI/src/lib/sage/sageEngine.js`) for SVG dynamic data binding and auxiliary panel management.

### SageEngine Class Features
- **Script API Integration**: Sets up lookup maps (`_V`, `_F`, `_S`, `_T`) and script functions for screen-authored logic [src/AdminUI/src/lib/sage/sageEngine.js:137-165](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L137-L165).
- **Dynamic Expression Evaluation**: Evaluates custom expressions and string selections (`!JSON`, `!STR`, `$J`, `$S`) on point property values [src/AdminUI/src/lib/sage/sageEngine.js:153-155](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L153-L155).
- **Embedded Alarm Box (`AlarmBoxPanel`)**: Manages `sageAlarmBox.js` (`src/AdminUI/src/lib/sage/sageAlarmBox.js`), which displays the substation's currently alarmed points in a compact, hover-expandable box at the top-right corner of the Display Viewer [src/AdminUI/src/lib/sage/sageAlarmBox.js:25-120](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L25-L120).
- **Preview Overlay**: Powers display preview cards when hovering over screen links [src/AdminUI/src/lib/sage/sageEngine.js:92](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L92).

Title: "SageEngine Component Interactions"
```mermaid
graph LR
    subgraph "Vue_Components"
        DisplayViewerPage["DisplayViewerPage.vue"]
        TabularViewerPage["TabularViewerPage.vue"]
    end

    subgraph "Core_Engine_sageEngine"
        SageEngine["SageEngine Class sageEngine.js"]
        AlarmBoxPanel["AlarmBoxPanel sageAlarmBox.js"]
    end

    subgraph "Data_Layer_opcClient"
        opcClient["opcClient.js"]
    end

    DisplayViewerPage --> SageEngine
    SageEngine --> AlarmBoxPanel
    TabularViewerPage --> opcClient
```

Sources: [src/AdminUI/src/lib/sage/sageEngine.js:75-165](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js#L75-L165), [src/AdminUI/src/lib/sage/sageAlarmBox.js:25-120](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L25-L120), [src/AdminUI/src/components/DisplayViewerPage.vue:1-128](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue#L1-L128), [src/AdminUI/src/components/TabularViewerPage.vue:1-128](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L1-L128)

---

## Detailed Viewer Functionality

### Display Viewer (`DisplayViewerPage.vue`)
- Renders synoptic SVG displays parsed by `SageEngine` [src/AdminUI/src/components/DisplayViewerPage.vue:118-119](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue#L118-L119).
- Provides navigation controls, zoom/pan operations, slideshow mode, and "Time Machine" historical replay mode [src/AdminUI/src/components/DisplayViewerPage.vue:23-116](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue#L23-L116).
- Coordinates with `AlarmBoxPanel` to render the embedded alarm summary box [src/AdminUI/src/components/DisplayViewerPage.vue:94-97](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue#L94-L97).

### Tabular and Alarm Viewers (`TabularViewerPage.vue` and `AlarmsViewerPage.vue`)
- **Tabular Viewer**: Presents real-time tags with filtering options for Substation (`group1`), Bay (`group2`), and checkboxes for commandable or abnormal status [src/AdminUI/src/components/TabularViewerPage.vue:4-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L4-L16). It normalizes raw OPC results into virtualized rows with status qualifiers.
- **Alarms Viewer**: Instantiated via `AlarmsViewerPage.vue` or tab modes with specialized alarm filter chips, priority badge counters, bulk acknowledgment (F8), and audio silencing triggers [src/AdminUI/src/components/AlarmsViewerPage.vue:4-58](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue#L4-L58). Acknowledgment calls `writeAck` to update bitmask flags in MongoDB.

### Events Viewer (`EventsViewerPage.vue`)
- Displays historical and realtime SOE events across multiple modes: Normal, Aggregated, Panic, Frozen, and Historical [src/AdminUI/src/components/EventsViewerPage.vue:5-12](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue#L5-L12).
- Supports GPS/Local time display toggling, substation filtering menus, `ackAll`, `removeAll`, audio silencing, font resizing, and historical date/time queries [src/AdminUI/src/components/EventsViewerPage.vue:14-81](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue#L14-L81).

### Trend and Curves (`TrendViewerPage.vue`)
- Renders historical trend charts with SVG polylines, axes, ticks, limit lines, and real-time tails [src/AdminUI/src/components/TrendViewerPage.vue:76-182](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TrendViewerPage.vue#L76-L182).
- Supports panning, zooming, marker inspection, and CSV data export [src/AdminUI/src/components/TrendViewerPage.vue:4-60](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TrendViewerPage.vue#L4-L60).

Sources: [src/AdminUI/src/components/DisplayViewerPage.vue:1-128](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DisplayViewerPage.vue#L1-L128), [src/AdminUI/src/components/TabularViewerPage.vue:1-128](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L1-L128), [src/AdminUI/src/components/AlarmsViewerPage.vue:1-127](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue#L1-L127), [src/AdminUI/src/components/EventsViewerPage.vue:1-123](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue#L1-L123), [src/AdminUI/src/components/TrendViewerPage.vue:1-86](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TrendViewerPage.vue#L1-L86)

---

## Configuration Reference

Customization is handled via settings in `src/AdminUI/src/lib/viewersConfig.js` and runtime overrides in `public/conf/config_viewers.js` [src/AdminUI/src/lib/viewersConfig.js:1-145](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L1-L145).

### Configuration Parameters
| Parameter | Default | Description |
| :--- | :--- | :--- |
| `ScreenViewer_RefreshTime` | `3` | Polling interval for synoptic displays (seconds) [src/AdminUI/src/lib/viewersConfig.js:77](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L77) |
| `EventsViewer_MaxHistoricalEvents` | `2500` | Limit for SOE history retrieval [src/AdminUI/src/lib/viewersConfig.js:60](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L60) |
| `TabularViewer_RefreshTime` | `3` | Polling interval for tabular/alarm grids [src/AdminUI/src/lib/viewersConfig.js:43](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L43) |
| `ColorOfPriority` | `['red', 'yellow', ...]` | Priority colors for alarms/tabular viewers [src/AdminUI/src/lib/viewersConfig.js:11-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L11-L23) |
| `ColorOfSubstation` | `['cadetblue', 'brown', ...]` | Substation colors (`group1`) [src/AdminUI/src/lib/viewersConfig.js:25-36](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L25-L36) |

Sources: [src/AdminUI/src/lib/viewersConfig.js:1-145](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L1-L145)

---
