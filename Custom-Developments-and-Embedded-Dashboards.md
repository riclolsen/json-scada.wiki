# Custom Developments and Embedded Dashboards

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/AdminUI/package-lock.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package-lock.json)
- [src/custom-developments/advanced_dashboard/package-lock.json](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/package-lock.json)
- [src/custom-developments/advanced_dashboard/package.json](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/package.json)
- [src/custom-developments/advanced_dashboard/src/components/HistoricalDataPlot.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/HistoricalDataPlot.tsx)
- [src/custom-developments/advanced_dashboard/src/components/RealTimeArcGauge.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/RealTimeArcGauge.tsx)
- [src/custom-developments/advanced_dashboard/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts)
- [src/custom-developments/basic_bargraph/package-lock.json](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/package-lock.json)
- [src/custom-developments/basic_bargraph/package.json](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/package.json)
- [src/custom-developments/basic_bargraph/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/basic_bargraph/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/src/lib/scadaOpcApi.ts)
- [src/custom-developments/transformer_with_command/package-lock.json](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/package-lock.json)
- [src/custom-developments/transformer_with_command/package.json](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/package.json)
- [src/custom-developments/transformer_with_command/src/components/EventsGrid.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/components/EventsGrid.tsx)
- [src/custom-developments/transformer_with_command/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/transformer_with_command/src/components/TransformerCard.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/components/TransformerCard.tsx)
- [src/custom-developments/transformer_with_command/src/components/TransformerDiagram.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/components/TransformerDiagram.tsx)
- [src/custom-developments/transformer_with_command/src/components/ui/stat.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/components/ui/stat.tsx)
- [src/custom-developments/transformer_with_command/src/layouts/Layout.astro](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/layouts/Layout.astro)
- [src/custom-developments/transformer_with_command/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/lib/scadaOpcApi.ts)
- [src/custom-developments/transformer_with_command/src/lib/viz.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/lib/viz.ts)
- [src/custom-developments/transformer_with_command/src/pages/index.astro](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/pages/index.astro)
- [src/custom-developments/transformer_with_command/src/styles/globals.css](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/styles/globals.css)
- [src/custom-developments/transformer_with_command/tailwind.config.mjs](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/tailwind.config.mjs)

</details>



This page provides an overview of the custom-development projects in JSON-SCADA (`advanced_dashboard`, `basic_bargraph`, `transformer_with_command`, and `substation-3d`) and details how these Astro and React-based applications embed into the HMI framework. JSON-SCADA supports building modern, responsive web applications that leverage the backend SCADA infrastructure through a shared OPC Web HMI client API.

Sources: [src/custom-developments/advanced_dashboard/package.json:1-40](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/package.json#L1-L40), [src/custom-developments/transformer_with_command/src/pages/index.astro:1-34](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/pages/index.astro#L1-L34)

---

## Overview of Custom Projects

JSON-SCADA includes several reference implementations built using **Astro** and **React**, styled with Tailwind CSS and Radix UI / Shadcn components. These projects serve as advanced HMI modules or standalone operator dashboards that connect directly to the SCADA runtime.

```mermaid
graph TD
    subgraph "Custom Developments"
        A["advanced_dashboard"]
        B["basic_bargraph"]
        C["transformer_with_command"]
        D["substation-3d"]
    end
    subgraph "Shared Client & SCADA API"
        E["scadaOpcApi.ts"]
        F["SCADA Realtime Server /Invoke/"]
    end
    A --> E
    B --> E
    C --> E
    D --> E
    E --> F
```

### Project Catalog

| Project Name | Technology Stack | Core Purpose |
| :--- | :--- | :--- |
| `advanced_dashboard` | Astro, React, Recharts, SWR | High-density multi-tag historical trending, analytical plots, and real-time summaries [src/custom-developments/advanced_dashboard/package.json:1-40](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/package.json#L1-L40), [src/custom-developments/advanced_dashboard/src/components/HistoricalDataPlot.tsx:1-25](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/HistoricalDataPlot.tsx#L1-L25) |
| `basic_bargraph` | Astro, React | Lightweight widget displaying real-time bar graphs for immediate process visibility [src/custom-developments/basic_bargraph/package.json:1-39](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/package.json#L1-L39) |
| `transformer_with_command` | Astro, React, Lucide | Domain-specific power apparatus monitoring (e.g., KAW2 TR1) with integrated command execution and event logs [src/custom-developments/transformer_with_command/src/pages/index.astro:1-34](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/pages/index.astro#L1-L34) |
| `substation-3d` | Astro, React | Three-dimensional interactive substation visualization embedded into operational displays |

Sources: [src/custom-developments/advanced_dashboard/package.json:1-40](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/package.json#L1-L40), [src/custom-developments/transformer_with_command/src/pages/index.astro:1-34](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/pages/index.astro#L1-L34)

---

## Communication via `scadaOpcApi.ts`

Custom developments communicate with the JSON-SCADA backend via the OPC Web HMI API (`/Invoke/`), utilizing TypeScript definitions and structures provided in `scadaOpcApi.ts`. This module defines standard OPC UA namespaces, attribute IDs, service codes, and node structures (`OpcNodeId`, `OpcNodeToRead`) required to query real-time data, historical logs, and issue control commands.

```typescript
export const OpcNamespaces = {
  Mongodb: 2,
  Postgresql: 3,
}

export interface OpcNodeId {
  IdType: (typeof OpcKeyType)[keyof typeof OpcKeyType]
  Id: string | number | undefined
  Namespace: (typeof OpcNamespaces)[keyof typeof OpcNamespaces]
}
```

Sources: [src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts:8-203](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts#L8-L203)

---

## Child Pages

For detailed technical guides and workflows, refer to the following child pages:

- **11.1 [Building and Deploying a Custom Page](/riclolsen/json-scada/wiki/Building-and-Deploying-a-Custom-Page)** — Step-by-step workflow for creating, building, and registering a custom development page, including details on the shared `scadaOpcApi` client.
- **11.2 [Automation Integrations: Node-RED and n8n](/riclolsen/json-scada/wiki/Automation-Integrations-Node-RED-and-n8n)** — Documentation for the `node-red-driver` protocol bridge, `n8n-client`, and their respective integration workflows.

Sources: [src/custom-developments/transformer_with_command/src/pages/index.astro:1-34](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/pages/index.astro#L1-L34)

---
