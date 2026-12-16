# Building and Deploying a Custom Page

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/svg-scada/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/svg-scada/SKILL.md)
- [src/custom-developments/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/AGENTS.md)
- [src/custom-developments/README.md](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md)
- [src/custom-developments/advanced_dashboard/src/components/HistoricalDataPlot.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/HistoricalDataPlot.tsx)
- [src/custom-developments/advanced_dashboard/src/components/RealTimeArcGauge.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/RealTimeArcGauge.tsx)
- [src/custom-developments/advanced_dashboard/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts)
- [src/custom-developments/basic_bargraph/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/basic_bargraph/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/basic_bargraph/src/lib/scadaOpcApi.ts)
- [src/custom-developments/transformer_with_command/src/components/RealTimeBarGraph.tsx](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/components/RealTimeBarGraph.tsx)
- [src/custom-developments/transformer_with_command/src/lib/scadaOpcApi.ts](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/transformer_with_command/src/lib/scadaOpcApi.ts)
- [src/iec61131-go/examples/level_control/project.json](https://github.com/riclolsen/json-scada/blob/master/src/iec61131-go/examples/level_control/project.json)
- [src/mcp-json-scada-db/src/jsonscada/custom-dev.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/custom-dev.ts)
- [src/mcp-json-scada-db/src/tools/custom-dev.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/custom-dev.ts)
- [src/svg-display-editor/README.md](https://github.com/riclolsen/json-scada/blob/master/src/svg-display-editor/README.md)
- [svg/.agents/skills/svg-scada/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/svg/.agents/skills/svg-scada/SKILL.md)
- [svg/kor1-PergolaGrid.svg](https://github.com/riclolsen/json-scada/blob/master/svg/kor1-PergolaGrid.svg)

</details>



Custom development pages provide specialized web applications—such as advanced dashboards, equipment faceplates, and dedicated process views—that integrate directly into the JSON-SCADA platform. These applications are served securely by the realtime authentication server and communicate with live process variables via a shared client library (`scadaOpcApi`).

Sources: [src/custom-developments/README.md:1-8](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L1-L8), [src/custom-developments/AGENTS.md:1-10](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/AGENTS.md#L1-L10)

---

## 1. Custom Application Architecture and Serving Workflow

Custom apps reside in the `src/custom-developments/` directory. Each application folder represents a standalone project built using Astro, React, and Tailwind CSS. The `server_realtime_auth` service scans these directories at startup. If a built distribution (`dist/index.html`) is present, the server mounts a static route under `/custom-developments/<folder>/`.

```mermaid
graph TD
    UserBrowser["Browser Client"] -->|Request /custom-developments/app/| AuthServer["server_realtime_auth"]
    AuthServer -->|Check Session Cookie| RouteHandler["Static Route Handler"]
    RouteHandler -->|Serve dist/index.html| AppBundle["Astro/React SPA Bundle"]
    AppBundle -->|Invoke Web API /Invoke/| RealtimeEngine["Realtime Data Engine"]

    subsystem FileSystem
        TemplateDir["src/custom-developments/<folder>/"] -->|npm run build| DistFolder["dist/index.html"]
    end
```
*Figure 1: Natural Language to Code Entity Space - Application Serving & Routing Workflow.*

Sources: [src/custom-developments/README.md:7-16](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L7-L16), [src/custom-developments/AGENTS.md:14-16](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/AGENTS.md#L14-L16), [src/mcp-json-scada-db/src/jsonscada/custom-dev.ts:18-22](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/custom-dev.ts#L18-L22)

---

## 2. Using and Extending the Shared `scadaOpcApi` Client

All custom developments communicate with the SCADA server through the shared client library located at `src/lib/scadaOpcApi.ts` [src/custom-developments/README.md:13-17](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L13-L17). This module mimics an OPC-UA WebHMI client interface, translating method calls into JSON-RPC style payloads sent via HTTP POST to `/Invoke/`.

```mermaid
graph LR
    CustomComponent["React Component"] -->|Call Function| ApiModule["src/lib/scadaOpcApi.ts"]
    ApiModule -->|Serialize OPC Request| HttpFetch["fetch('/Invoke/')"]
    HttpFetch -->|Cookie Session| ServerAuth["server_realtime_auth"]
    ServerAuth -->|Return DataPoint[]| ApiModule
    ApiModule -->|Resolve Promise| CustomComponent
```
*Figure 2: Natural Language to Code Entity Space - Data Flow through `scadaOpcApi`.*

The module exports several core methods, data interfaces, and status code constants:

- `scadaOpcApi.getRealTimeData(variables: string[]): Promise<DataPoint[]>` [src/custom-developments/README.md:23-26](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L23-L26)
- `scadaOpcApi.getRealtimeFilteredData(group1Filter: string, group2Filter: string, onlyAlarms: boolean): Promise<DataPoint[]>` [src/custom-developments/README.md:29-33](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L29-L33)
- `scadaOpcApi.getHistoricalData(tag: string, timeBegin: Date, timeEnd: Date | null): Promise<HistoricalData[]>` [src/custom-developments/README.md:36-40](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L36-L40)
- `scadaOpcApi.issueCommand(commandTag: string, value: number): Promise<CommandResult>` [src/custom-developments/README.md:53-56](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L53-L56)
- `scadaOpcApi.getCommandAckStatus(commandTag: string, commandHandle: string): Promise<OpcStatusCode>` [src/custom-developments/README.md:60-63](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L60-L63)

Quality metrics and acknowledgements are validated against exported enums such as `OpcStatusCodes` (`Good: 0`, `Bad: 0x80000000`) and `OpcAcknowledge` bit masks [src/custom-developments/README.md:78-81](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L78-L81), [src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts:25-56](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts#L25-L56).

Sources: [src/custom-developments/README.md:13-84](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L13-L84), [src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts:1-56](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/advanced_dashboard/src/lib/scadaOpcApi.ts#L1-L56), [src/mcp-json-scada-db/src/jsonscada/custom-dev.ts:46-60](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/custom-dev.ts#L46-L60)

---

## 3. Step-by-Step Custom Page Creation Workflow

Creating and deploying a custom development page involves duplicating an existing reference template, implementing UI components, building assets, and registering the route.

| Step | Action | Description | Code / Configuration File |
| :--- | :--- | :--- | :--- |
| **1** | Duplicate Template | Copy one of the reference templates (`basic_bargraph`, `advanced_dashboard`, or `transformer_with_command`) to a new directory name. | `src/custom-developments/<your_app>/` [src/custom-developments/README.md:9-10](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L9-L10) |
| **2** | Install Dependencies | Run package installation inside the new application folder using Node.js 22.23.4+. | `npm ci` [src/custom-developments/README.md:5](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L5) |
| **3** | Implement UI & Logic | Edit UI components using React and import the API helper. Ensure `astro.config.mjs` retains its `base` path configuration. | `src/lib/scadaOpcApi.ts` [src/custom-developments/README.md:12-16](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L12-L16), [src/custom-developments/AGENTS.md:15](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/AGENTS.md#L15) |
| **4** | Build Application | Compile the Astro project into static distribution files. | `npm run build` [src/custom-developments/README.md:87-89](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L87-L89) |

Sources: [src/custom-developments/README.md:3-89](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L3-L89), [src/custom-developments/AGENTS.md:14-16](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/AGENTS.md#L14-L16)

---

## 4. Registration and Deployment

Because the realtime server builds its static route map upon initialization, newly created applications require a server restart to register their endpoints. Subsequent code builds only require a browser reload [src/custom-developments/README.md:91](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L91).

To register and test a new custom page:

1. Verify that `dist/index.html` has been successfully generated in the application folder [src/custom-developments/AGENTS.md:14](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/AGENTS.md#L14).
2. Restart the `server_realtime_auth` process:
   - On Linux (Supervisor):
     ```bash
     sudo supervisorctl restart server_realtime_auth
     ```
     [src/custom-developments/README.md:93-95](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L93-L95)
   - On Windows (PowerShell Administrator):
     ```powershell
     Restart-Service JSON_SCADA_server_realtime_auth
     ```
     [src/custom-developments/README.md:97-99](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L97-L99)
3. Log in to the Web HMI or AdminUI, navigate to the **Custom Developments** section, and verify that the application appears correctly under `/custom-developments/<folder>/` [src/custom-developments/README.md:7](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L7), [src/mcp-json-scada-db/src/jsonscada/custom-dev.ts:143-147](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/custom-dev.ts#L143-L147).

Sources: [src/custom-developments/README.md:91-103](https://github.com/riclolsen/json-scada/blob/master/src/custom-developments/README.md#L91-L103), [src/mcp-json-scada-db/src/jsonscada/custom-dev.ts:151-156](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/custom-dev.ts#L151-L156)

---
