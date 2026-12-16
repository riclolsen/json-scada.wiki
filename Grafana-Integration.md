# Grafana Integration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [conf-templates/grafana-dashboards/JSON SCADA Filtered Group1_2.json](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20Filtered%20Group1_2.json)
- [conf-templates/grafana-dashboards/JSON SCADA History Analog.json](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20History%20Analog.json)
- [conf-templates/grafana-dashboards/JSON SCADA History Digital.json](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20History%20Digital.json)
- [demo-docker/postgres_seed/init-user-db.sh](https://github.com/riclolsen/json-scada/blob/master/demo-docker/postgres_seed/init-user-db.sh)
- [demo-docker/sql_data/create_tables.sql](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/create_tables.sql)
- [demo-docker/sql_data/grafanaappdb.sql](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/grafanaappdb.sql)
- [demo-docker/sql_data/metabaseappdb.sql](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/metabaseappdb.sql)
- [sql/grafanaappdb.sql](https://github.com/riclolsen/json-scada/blob/master/sql/grafanaappdb.sql)
- [src/AdminUI/src/components/AboutPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AboutPage.vue)
- [src/AdminUI/src/components/GrafanaPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/GrafanaPage.vue)
- [src/AdminUI/src/components/LogViewerPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/LogViewerPage.vue)
- [src/AdminUI/src/components/MetabasePage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/MetabasePage.vue)

</details>



## Purpose and Scope

The purpose of this page is to document the integration of Grafana within the JSON-SCADA platform. Grafana serves as the primary high-level visualization and analytical engine for historical trend analysis, advanced data correlations, and multi-variable operational dashboards. This integration encompasses PostgreSQL/TimescaleDB data source wiring, pre-built dashboard templates, authentication proxy routing, and embedded mode UI integration via the AdminUI framework.

Sources: [src/AdminUI/src/components/GrafanaPage.vue:1-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/GrafanaPage.vue#L1-L16), [demo-docker/sql_data/create_tables.sql:40-112](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/create_tables.sql#L40-L112)

---

## Data Source and Database Schema Configuration

JSON-SCADA uses **PostgreSQL with TimescaleDB** as its historian database. Grafana connects to this database instance to execute both real-time snapshots and historical timeseries queries. Database initialization and seeding of the `grafanaappdb` schema are automated via initialization scripts [demo-docker/postgres_seed/init-user-db.sh:1-4](https://github.com/riclolsen/json-scada/blob/master/demo-docker/postgres_seed/init-user-db.sh#L1-L4).

### Core Views and Tables

To insulate Grafana from complex underlying data schemas, the database initialization exposes specialized views defined in `demo-docker/sql_data/create_tables.sql`:

| View / Table Name | Underlying Source | Code Role / Purpose |
| :--- | :--- | :--- |
| `grafana_hist` | `hist` hypertable | Maps historical records (`tag` to `metric`, `time_tag` to `time`), exposing raw values and JSON state metadata [demo-docker/sql_data/create_tables.sql:40-90](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/create_tables.sql#L40-L90). |
| `grafana_realtime` | `realtime_data` collection/table | Exposes current snapshots of active tags for instant dashboards and status widgets [demo-docker/sql_data/create_tables.sql:67-103](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/create_tables.sql#L67-L103). |
| `grafanaappdb` | PostgreSQL database | Stores Grafana internal metadata, including dashboards, panel states, alert rules, and user configs [sql/grafanaappdb.sql:45-71](https://github.com/riclolsen/json-scada/blob/master/sql/grafanaappdb.sql#L45-L71). |

Title: GrafanaDataflowAndStorage
```mermaid
graph TD
    InitUserDbSh["init-user-db.sh"] -->|Executes| CreateTableSql["create_tables.sql"]
    CreateTableSql -->|CreatesHypertable| HistTable["hist"]
    CreateTableSql -->|CreatesRealtimeTable| RealtimeTable["realtime_data"]
    CreateTableSql -->|ExposesView| GrafanaHistView["grafana_hist"]
    CreateTableSql -->|ExposesView| GrafanaRealtimeView["grafana_realtime"]
    GrafanaServer["Grafana Server"] -->|QueriesTimeSeries| GrafanaHistView
    GrafanaServer -->|QueriesRealtime| GrafanaRealtimeView
    GrafanaAppDbSql["grafanaappdb.sql"] -->|SeedsMetadata| GrafanaAppDb["grafanaappdb"]
    GrafanaServer -->|ReadsWritesDashboards| GrafanaAppDb
```
Sources: [demo-docker/postgres_seed/init-user-db.sh:1-4](https://github.com/riclolsen/json-scada/blob/master/demo-docker/postgres_seed/init-user-db.sh#L1-L4), [demo-docker/sql_data/create_tables.sql:40-112](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/create_tables.sql#L40-L112), [sql/grafanaappdb.sql:45-71](https://github.com/riclolsen/json-scada/blob/master/sql/grafanaappdb.sql#L45-L71)

---

## Dashboard Templates and Queries

JSON-SCADA supplies pre-configured JSON dashboard templates inside `conf-templates/grafana-dashboards/` designed for industrial SCADA workflows:

*   **JSON SCADA History Analog**: Utilizes standard timeseries panels querying `grafana_hist` with macro filters `$__timeFilter("time")` [conf-templates/grafana-dashboards/JSON SCADA History Analog.json:28-143](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20History%20Analog.json#L28-L143).
*   **JSON SCADA History Digital**: Implements state-timeline visualizations by extracting state strings from `value_json->>'s'` [conf-templates/grafana-dashboards/JSON SCADA History Digital.json:28-123](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20History%20Digital.json#L28-L123).
*   **JSON SCADA Filtered Group1_2**: Demonstrates hierarchical dashboard variables querying distinct `group1` metadata from `realtime_data` [conf-templates/grafana-dashboards/JSON SCADA Filtered Group1_2.json:240-256](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20Filtered%20Group1_2.json#L240-L256).

Title: DashboardTemplateToCodeMapping
```mermaid
graph TD
    HistoryAnalogJson["JSON SCADA History Analog.json"] -->|SelectsTimeValue| grafana_hist["grafana_hist"]
    HistoryDigitalJson["JSON SCADA History Digital.json"] -->|SelectsValueJsonS| grafana_hist
    FilteredGroupJson["JSON SCADA Filtered Group1_2.json"] -->|SelectsGroup1| realtime_data["realtime_data"]
    grafana_hist -->|MappedFrom| hist["hist"]
    realtime_data -->|MappedFrom| realtime_data_table["realtime_data"]
```
Sources: [conf-templates/grafana-dashboards/JSON SCADA History Digital.json:28-123](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20History%20Digital.json#L28-L123), [conf-templates/grafana-dashboards/JSON SCADA History Analog.json:28-143](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20History%20Analog.json#L28-L143), [conf-templates/grafana-dashboards/JSON SCADA Filtered Group1_2.json:240-256](https://github.com/riclolsen/json-scada/blob/master/conf-templates/grafana-dashboards/JSON%20SCADA%20Filtered%20Group1_2.json#L240-L256), [demo-docker/sql_data/create_tables.sql:40-104](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/create_tables.sql#L40-L104)

---

## Embedded Mode and AdminUI Integration

Grafana is integrated directly into the JSON-SCADA AdminUI as an embedded application iframe. The Vue.js component `src/AdminUI/src/components/GrafanaPage.vue` mounts the Grafana interface full-height inside the operator dashboard frame [src/AdminUI/src/components/GrafanaPage.vue:1-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/GrafanaPage.vue#L1-L16). Similar iframe wrappers are utilized for auxiliary tools such as `src/AdminUI/src/components/LogViewerPage.vue` [src/AdminUI/src/components/LogViewerPage.vue:1-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/LogViewerPage.vue#L1-L16) and `src/AdminUI/src/components/MetabasePage.vue` [src/AdminUI/src/components/MetabasePage.vue:1-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/MetabasePage.vue#L1-L16).

Title: AdminUIEmbeddingArchitecture
```mermaid
graph TD
    AdminUIContainer["AdminUI Container"] -->|RendersComponent| GrafanaPageVue["GrafanaPage.vue"]
    GrafanaPageVue -->|EmbedsIframe| iframeSrcGrafana["iframe src=/grafana"]
    iframeSrcGrafana -->|ProxiesThroughNginx| GrafanaServerProcess["Grafana Server"]
```
Sources: [src/AdminUI/src/components/GrafanaPage.vue:1-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/GrafanaPage.vue#L1-L16), [src/AdminUI/src/components/LogViewerPage.vue:1-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/LogViewerPage.vue#L1-L16), [src/AdminUI/src/components/MetabasePage.vue:1-16](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/MetabasePage.vue#L1-L16)

---

## Configuration and Deployment

Grafana instances are configured to operate behind the platform's reverse proxy under the `/grafana` subpath. Database connection pooling, user privileges, and read-only roles (such as the `grafana` user created in initialization scripts) ensure secure separation of duties between operational SCADA execution and analytical reporting.

Sources: [demo-docker/sql_data/create_tables.sql:105-113](https://github.com/riclolsen/json-scada/blob/master/demo-docker/sql_data/create_tables.sql#L105-L113), [demo-docker/postgres_seed/init-user-db.sh:1-4](https://github.com/riclolsen/json-scada/blob/master/demo-docker/postgres_seed/init-user-db.sh#L1-L4)

---
