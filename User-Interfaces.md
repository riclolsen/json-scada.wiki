# User Interfaces

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/AGENTS.md)
- [src/AdminUI/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/AGENTS.md)
- [src/AdminUI/package.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json)
- [src/AdminUI/src/components/SVGPreviewPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SVGPreviewPage.vue)
- [src/AdminUI/src/lib/navItems.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/navItems.js)
- [src/AdminUI/src/lib/sage/previewScripts.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/previewScripts.js)
- [src/AdminUI/src/lib/sage/sageEngine.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageEngine.js)

</details>



JSON-SCADA provides a comprehensive suite of web-based user interfaces and visualization tools designed for system management, real-time industrial monitoring, alarm handling, and historical analysis. These interfaces are served via the Nginx web server and implemented using modern single-page application architectures.

The visualization ecosystem is structured via navigation definitions (`src/AdminUI/src/lib/navItems.js`) and sidebar components (`src/AdminUI/src/components/AppSidebar.vue`) [src/AdminUI/src/lib/navItems.js:1-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/navItems.js#L1-L16), [src/AdminUI/src/components/AppSidebar.vue:1-11](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AppSidebar.vue#L1-L11). It is divided into specialized operational HMI viewers, an administrative management console, and embedded dashboarding integrations.

### System Interface Overview

The following diagram illustrates the relationship between the front-end visualization components, navigation libraries, and configuration stores.

**UI Component Architecture**
```mermaid
graph TD
    subgraph "ClientBrowser"
        App["src/AdminUI/src/App.vue"]
        Sidebar["src/AdminUI/src/components/AppSidebar.vue"]
        DisplayViewer["src/AdminUI/src/components/DisplayViewerPage.vue"]
        EventsViewer["src/AdminUI/src/components/EventsViewerPage.vue"]
        TabularViewer["src/AdminUI/src/components/TabularViewerPage.vue"]
    end

    subgraph "CoreLibraries"
        NavItems["src/AdminUI/src/lib/navItems.js"]
        ViewersCfg["src/AdminUI/src/lib/viewersConfig.js"]
        I18n["src/AdminUI/src/i18n.js"]
    end

    Sidebar --> NavItems
    App --> I18n
    DisplayViewer --> ViewersCfg
    TabularViewer --> ViewersCfg
```
Sources: [src/AdminUI/src/lib/navItems.js:1-27](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/navItems.js#L1-L27), [src/AdminUI/src/components/AppSidebar.vue:1-32](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AppSidebar.vue#L1-L32), [src/AdminUI/src/lib/viewersConfig.js:9-48](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L9-L48)

The following diagram bridges natural language interface concepts to exact codebase entity spaces for configuration, navigation, and localization.

**Natural Language to Code Entity Mapping**
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        NavConcept["Navigation Menu and Rights Filtering"]
        SidebarConcept["Application Sidebar Drawer"]
        ConfigConcept["Viewer Default Properties and Overrides"]
        LocaleConcept["Multi-language Localization Setup"]
    end

    subgraph "CodeEntitySpace"
        NavCode["src/AdminUI/src/lib/navItems.js"]
        SideCode["src/AdminUI/src/components/AppSidebar.vue"]
        CfgCode["src/AdminUI/src/lib/viewersConfig.js"]
        I18nCode["src/AdminUI/src/i18n.js"]
    end

    NavConcept --> NavCode
    SidebarConcept --> SideCode
    ConfigConcept --> CfgCode
    LocaleConcept --> I18nCode
```
Sources: [src/AdminUI/src/lib/navItems.js:18-81](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/navItems.js#L18-L81), [src/AdminUI/src/components/AppSidebar.vue:28-96](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AppSidebar.vue#L28-L96), [src/AdminUI/src/lib/viewersConfig.js:9-120](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L9-L120)

---

## 6.1 Web HMI Interface

The Web HMI subsystem comprises high-performance operational viewers implemented as native Vue components (`DisplayViewerPage.vue`, `EventsViewerPage.vue`, `TabularViewerPage.vue`). These viewers handle real-time data streaming, dynamic property binding, alarm acknowledgement workflows, and graphical synoptic visualization using configurable parameters defined in `src/AdminUI/src/lib/viewersConfig.js`.

For details, see [Web HMI Interface](/riclolsen/json-scada/wiki/Web-HMI-Interface).

Sources: [src/AdminUI/src/lib/viewersConfig.js:1-120](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/viewersConfig.js#L1-L120)

---

## 6.2 Admin UI

The Admin UI is a Vue.js 3 single-page application built with Vuetify components (`src/AdminUI`). It provides centralized management for protocol driver instances, connection parameters, tagging tables, user permissions, multi-language localization, and theme customization managed via `src/AdminUI/src/components/AppSidebar.vue`.

For details, see [Admin UI](/riclolsen/json-scada/wiki/Admin-UI).

Sources: [src/AdminUI/src/lib/navItems.js:1-81](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/navItems.js#L1-L81), [src/AdminUI/src/components/AppSidebar.vue:1-168](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AppSidebar.vue#L1-L168)

---

## 6.3 Grafana Integration

JSON-SCADA integrates Grafana for advanced time-series plotting, trending, and dashboard creation. Grafana connects directly to the PostgreSQL/TimescaleDB historian to query long-term historical records. The web application embeds Grafana dashboards within the Vue layout and supports authentication proxy integration for single sign-on access.

For details, see [Grafana Integration](/riclolsen/json-scada/wiki/Grafana-Integration).

Sources: [src/AdminUI/src/lib/navItems.js:28-40](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/navItems.js#L28-L40)

---
