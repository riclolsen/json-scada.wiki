# Admin UI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/AdminUI/src/components/AdminPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AdminPage.vue)
- [src/AdminUI/src/components/LoginPage.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/LoginPage.vue)
- [src/AdminUI/src/components/ProtocolConnectionsTab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/ProtocolConnectionsTab.vue)
- [src/AdminUI/src/components/ProtocolDriverInstancesTab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/ProtocolDriverInstancesTab.vue)
- [src/AdminUI/src/components/RolesManagementTab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/RolesManagementTab.vue)
- [src/AdminUI/src/components/SystemSettingsTab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SystemSettingsTab.vue)
- [src/AdminUI/src/components/TagsTab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TagsTab.vue)
- [src/AdminUI/src/components/UserActions.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserActions.vue)
- [src/AdminUI/src/components/UserManagementTab.vue](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserManagementTab.vue)
- [src/AdminUI/src/locales/ar.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ar.json)
- [src/AdminUI/src/locales/de.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json)
- [src/AdminUI/src/locales/es.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/es.json)
- [src/AdminUI/src/locales/fa.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/fa.json)
- [src/AdminUI/src/locales/fr.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/fr.json)
- [src/AdminUI/src/locales/it.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/it.json)
- [src/AdminUI/src/locales/ja.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ja.json)
- [src/AdminUI/src/locales/pt.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/pt.json)
- [src/AdminUI/src/locales/ru.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ru.json)
- [src/AdminUI/src/locales/uk.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/uk.json)
- [src/AdminUI/src/locales/zh.json](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/zh.json)

</details>



The **Admin UI** is a web-based management console built with **Vue.js 3**, **Vuetify 4**, and **Vite** [src/AdminUI/package.json:2-3](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L2-L3). It provides a centralized interface for system configuration, user management, security controls, protocol driver instance tuning, and real-time data visualization. The application is served as a Single Page Application (SPA) and interacts with backend microservices (`server_realtime_auth`) via RESTful APIs and GraphQL.

Sources: [src/AdminUI/package.json:2-3](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L2-L3)

---

## Application Architecture

The Admin UI resides entirely within the `src/AdminUI` directory and leverages the Vue Composition API with a modular component hierarchy. It supports responsive layout design, client-side routing via `vue-router` [src/AdminUI/package.json:32](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L32), and runtime theme toggling.

### Authentication and Session Management
Authentication is controlled by `LoginPage.vue` using **JWT (JSON Web Tokens)** persisted in secure cookies.

*   **Login Flow**: User credentials are submitted to `server_realtime_auth`, establishing session context upon success.
*   **LDAP Integration**: The user management module checks for LDAP-provisioned accounts (JIT provisioning), displaying Distinguished Names (DN) and sync timestamps while restricting native password modifications [src/AdminUI/src/components/UserManagementTab.vue:145-160](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserManagementTab.vue#L145-L160).
*   **Password Management**: Non-LDAP users can update credentials via integrated password-change dialogs [src/AdminUI/src/locales/de.json:179-183](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L179-L183).

Sources: [src/AdminUI/src/components/UserManagementTab.vue:145-160](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserManagementTab.vue#L145-L160), [src/AdminUI/src/locales/de.json:179-183](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L179-L183)

### Navigation and Routing
Routing maps administrative features to their corresponding Vue single-file components:

| Feature | Code Entity (Component/File) | Purpose |
| :--- | :--- | :--- |
| **User Auth** | `LoginPage.vue` | JWT-based sign-in and session initiation. |
| **Management** | `AdminPage.vue` | Parent container hosting configuration tabs [src/AdminUI/src/components/AdminPage.vue:4-31](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AdminPage.vue#L4-L31). |
| **Protocol Conns**| `ProtocolConnectionsTab.vue` | Connection parameter management [src/AdminUI/src/components/ProtocolConnectionsTab.vue:1-62](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/ProtocolConnectionsTab.vue#L1-L62). |
| **Tags CRUD** | `TagsTab.vue` | Real-time tag definition and scaling [src/AdminUI/src/components/TagsTab.vue:1-80](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TagsTab.vue#L1-L80). |
| **Audit Logs** | `UserActions.vue` | Operator audit and action tracking [src/AdminUI/src/components/UserActions.vue:1-37](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserActions.vue#L1-L37). |

Sources: [src/AdminUI/package.json:32](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/package.json#L32), [src/AdminUI/src/components/AdminPage.vue:4-31](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AdminPage.vue#L4-L31), [src/AdminUI/src/components/ProtocolConnectionsTab.vue:1-152](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/ProtocolConnectionsTab.vue#L1-L152), [src/AdminUI/src/components/TagsTab.vue:1-80](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TagsTab.vue#L1-L80), [src/AdminUI/src/components/UserActions.vue:1-37](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserActions.vue#L1-L37)

---

## Admin Configuration Tabs

The `AdminPage.vue` component acts as the orchestrator for administrative modules [src/AdminUI/src/components/AdminPage.vue:4-31](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AdminPage.vue#L4-L31).

### Protocol Management
1.  **ProtocolDriverInstancesTab**: Oversees protocol driver lifecycles, log verbosity (Minimum, Basic, Detailed, Maximum), and redundancy settings [src/AdminUI/src/locales/de.json:14-19](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L14-L19).
2.  **ProtocolConnectionsTab**: Configures network endpoints, link addresses, common addresses, and driver mapping parameters [src/AdminUI/src/components/ProtocolConnectionsTab.vue:1-152](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/ProtocolConnectionsTab.vue#L1-L152).

Sources: [src/AdminUI/src/locales/de.json:14-19](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L14-L19), [src/AdminUI/src/components/ProtocolConnectionsTab.vue:1-152](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/ProtocolConnectionsTab.vue#L1-L152)

### Tag, System, and Audit Management
*   **TagsTab**: Interfaces with `realtimeData` to configure point identifiers, descriptions, deadbands, and alarm thresholds [src/AdminUI/src/components/TagsTab.vue:1-80](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TagsTab.vue#L1-L80).
*   **SystemSettingsTab**: Manages global system parameters, database connection strings, and historian configuration [src/AdminUI/src/components/SystemSettingsTab.vue:1-20](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SystemSettingsTab.vue#L1-L20).
*   **UserActions**: Displays audit trails for command execution and administrative operations [src/AdminUI/src/components/UserActions.vue:1-37](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserActions.vue#L1-L37).

Sources: [src/AdminUI/src/components/TagsTab.vue:1-80](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TagsTab.vue#L1-L80), [src/AdminUI/src/components/SystemSettingsTab.vue:1-20](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/SystemSettingsTab.vue#L1-L20), [src/AdminUI/src/components/UserActions.vue:1-37](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserActions.vue#L1-L37)

### Role-Based Access Control (RBAC)
The **RolesManagementTab** provides granular access control configuration.
*   **Permissions**: Includes capabilities such as `sendCommands`, `ackAlarms`, `substituteValues`, `enterManuals`, and `enterLimits` [src/AdminUI/src/locales/zh.json:251-260](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/zh.json#L251-L260).
*   **Data Restrictions**: Roles can be scoped to specific tag groups via `canViewGroup1List` and `canCommandGroup1List` filters [src/AdminUI/src/locales/zh.json:244-245](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/zh.json#L244-L245).

Sources: [src/AdminUI/src/locales/zh.json:244-260](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/zh.json#L244-L260)

Title: "Configuration Data Flow Diagram"
```mermaid
graph TD
    AdminPage["AdminPage.vue"] --> TagsTab["TagsTab.vue"]
    AdminPage --> ProtocolConnectionsTab["ProtocolConnectionsTab.vue"]
    AdminPage --> RolesManagementTab["RolesManagementTab.vue"]
    AdminPage --> UserManagementTab["UserManagementTab.vue"]
    AdminPage --> ProtocolDriverInstancesTab["ProtocolDriverInstancesTab.vue"]
    AdminPage --> SystemSettingsTab["SystemSettingsTab.vue"]
    AdminPage --> UserActions["UserActions.vue"]

    TagsTab -- "CRUD /tags" --> server_realtime_auth["server_realtime_auth"]
    ProtocolConnectionsTab -- "CRUD /protocolConnections" --> server_realtime_auth
    RolesManagementTab -- "CRUD /roles" --> server_realtime_auth
    UserManagementTab -- "CRUD /users" --> server_realtime_auth
    ProtocolDriverInstancesTab -- "CRUD /protocolDriverInstances" --> server_realtime_auth
    SystemSettingsTab -- "CRUD /systemSettings" --> server_realtime_auth
    UserActions -- "Read /userActions" --> server_realtime_auth

    server_realtime_auth --> tags_Collection["tags_Collection"]
    server_realtime_auth --> protocolConnections_Collection["protocolConnections_Collection"]
    server_realtime_auth --> roles_Collection["roles_Collection"]
    server_realtime_auth --> users_Collection["users_Collection"]
    server_realtime_auth --> protocolDriverInstances_Collection["protocolDriverInstances_Collection"]
    server_realtime_auth --> systemSettings_Collection["systemSettings_Collection"]
    server_realtime_auth --> userActions_Collection["userActions_Collection"]
```

Sources: [src/AdminUI/src/components/ProtocolConnectionsTab.vue:1-60](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/ProtocolConnectionsTab.vue#L1-L60), [src/AdminUI/src/components/UserManagementTab.vue:13-37](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/UserManagementTab.vue#L13-L37), [src/AdminUI/src/components/TagsTab.vue:1-80](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TagsTab.vue#L1-L80), [src/AdminUI/src/components/AdminPage.vue:4-31](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AdminPage.vue#L4-L31), [src/AdminUI/src/locales/zh.json:244-260](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/zh.json#L244-L260)

---

## Localization (i18n) and Theme Customization

Multi-language support is implemented using `vue-i18n`. The UI provides complete dictionaries for English, Portuguese, Spanish, German, French, Italian, Russian, Ukrainian, Arabic, Persian, Japanese, and Chinese [src/AdminUI/src/locales/de.json:1-22](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L1-L22), [src/AdminUI/src/locales/ar.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ar.json#L1-L23), [src/AdminUI/src/locales/fa.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/fa.json#L1-L23), [src/AdminUI/src/locales/it.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/it.json#L1-L23), [src/AdminUI/src/locales/es.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/es.json#L1-L23), [src/AdminUI/src/locales/pt.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/pt.json#L1-L23), [src/AdminUI/src/locales/ru.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ru.json#L1-L23), [src/AdminUI/src/locales/ja.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ja.json#L1-L23), [src/AdminUI/src/locales/zh.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/zh.json#L1-L23). Translation assets reside within `src/AdminUI/src/locales/`.

Theme customization is managed through Vuetify's native theme engine, permitting seamless switching between light and dark palettes across administrative and operational views.

Sources: [src/AdminUI/src/locales/de.json:1-22](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L1-L22), [src/AdminUI/src/locales/ar.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ar.json#L1-L23), [src/AdminUI/src/locales/fa.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/fa.json#L1-L23), [src/AdminUI/src/locales/it.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/it.json#L1-L23), [src/AdminUI/src/locales/es.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/es.json#L1-L23), [src/AdminUI/src/locales/pt.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/pt.json#L1-L23), [src/AdminUI/src/locales/ru.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ru.json#L1-L23), [src/AdminUI/src/locales/ja.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/ja.json#L1-L23), [src/AdminUI/src/locales/zh.json:1-23](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/zh.json#L1-L23)

---

## Operational Viewers Integration

The operational portal links users to visualization tools and viewers [src/AdminUI/src/components/DashboardPage.vue:1-38](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DashboardPage.vue#L1-L38).

### Embedded Viewers
*   **DisplayViewerPage**: Renders SVG synoptics using the internal rendering engine [src/AdminUI/src/locales/de.json:30](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L30).
*   **AlarmsViewerPage**: Manages active alarms and user acknowledgments [src/AdminUI/src/locales/de.json:31](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L31).
*   **EventsViewerPage**: Displays Sequence of Events (SOE) logs across operational modes [src/AdminUI/src/locales/de.json:137-142](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L137-L142).
*   **TabularViewerPage**: Grid view of real-time tag values, quality flags, and metadata [src/AdminUI/src/locales/de.json:63-74](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L63-L74).
*   **LogViewerPage**: Streams system diagnostics and logs [src/AdminUI/src/locales/de.json:34](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L34).

Sources: [src/AdminUI/src/locales/de.json:29-142](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L29-L142), [src/AdminUI/src/components/DashboardPage.vue:1-38](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DashboardPage.vue#L1-L38)

Title: "Operational Navigation and Data Flow Diagram"
```mermaid
graph LR
    DashboardPage["DashboardPage.vue"] -- "Navigates" --> DisplayViewerPage["DisplayViewerPage"]
    DashboardPage -- "Navigates" --> EventsViewerPage["EventsViewerPage"]
    DashboardPage -- "Navigates" --> AlarmsViewerPage["AlarmsViewerPage"]
    DashboardPage -- "Navigates" --> GrafanaPage["GrafanaPage"]

    DisplayViewerPage -- "live_data" --> realtimeData_Collection["realtimeData_Collection"]
    EventsViewerPage -- "history" --> soeData_Collection["soeData_Collection"]
    AlarmsViewerPage -- "status" --> realtimeData_Collection
```

Sources: [src/AdminUI/src/locales/de.json:29-142](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/locales/de.json#L29-L142), [src/AdminUI/src/components/DashboardPage.vue:1-38](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/DashboardPage.vue#L1-L38)

---
