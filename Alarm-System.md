# Alarm System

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
- [src/AdminUI/src/lib/sage/sageAlarmBox.js](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js)
- [src/alarm_beep/alarm_beep.js](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js)
- [src/alarm_beep/package.json](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/package.json)
- [src/cs_custom_processor/README.md](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/README.md)
- [src/cs_custom_processor/package.json](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/package.json)
- [src/demo_simul/index.js](https://github.com/riclolsen/json-scada/blob/master/src/demo_simul/index.js)
- [src/demo_simul/package.json](https://github.com/riclolsen/json-scada/blob/master/src/demo_simul/package.json)
- [src/grafana_alert2event/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/AGENTS.md)
- [src/grafana_alert2event/README.md](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/README.md)
- [src/grafana_alert2event/grafana_alert2event.js](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js)
- [src/grafana_alert2event/package.json](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/package.json)
- [src/server_realtime_auth/app/controllers/alarms.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/alarms.controller.js)
- [src/server_realtime_auth/app/services/alarm-list.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/alarm-list.js)

</details>



## Purpose and Scope

The JSON-SCADA alarm system provides real-time event detection, Sequence of Events (SOE) logging, alarm priority handling, operator acknowledgment workflows, and audible notification management. Centered around the `cs_data_processor` service, supporting microservices such as `grafana_alert2event` [src/grafana_alert2event/grafana_alert2event.js:2-4](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L2-L4) and `alarm_beep` [src/alarm_beep/alarm_beep.js:1-3](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L1-L3), and exposed through Web HMI viewers (`AlarmsViewerPage.vue`, `EventsViewerPage.vue`, `TabularViewerPage.vue`), the alarm subsystem guarantees high-reliability event tracking and operator notification across industrial deployments.

Sources: [src/alarm_beep/alarm_beep.js:1-3](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L1-L3), [src/grafana_alert2event/grafana_alert2event.js:2-4](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L2-L4)

## Alarm and Event Generation

Alarm detection occurs continuously as protocol drivers and simulators update measurement values in the realtime database collection (`realtimeData`).

### Limit Checking and State Transitions
Analog values are evaluated against configured high/low thresholds, while digital points trigger events and alarms based on bitwise state changes. When an abnormal condition or state transition occurs, the processing layer updates the point's alarm flags and generates corresponding Sequence of Events (SOE) records.

### External Alert Ingestion via Grafana
External alerts can be ingested and converted into JSON-SCADA SOE events and alarms using the `grafana_alert2event` service [src/grafana_alert2event/grafana_alert2event.js:2-4](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L2-L4). The HTTP endpoint at `/grafana_alert2event` parses incoming webhook payloads from Grafana Alerting (unified alerting or legacy payloads), extracts labels (`tag`, `priority`, `group1`, `pointKey`), and populates `soeData` [src/grafana_alert2event/grafana_alert2event.js:98-191](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L98-L191).

**Diagram: Alarm Generation and Grafana Integration Flow**
```mermaid
graph TD
    subgraph Natural_Language_Space
        ExternalAlert["GrafanaAlertWebhook"] -->|POST_request| grafana_alert2event_js["grafana_alert2event.js"]
    end

    subgraph Code_Entity_Space
        grafana_alert2event_js -->|extractAlerts| extractAlerts["extractAlerts"]
        extractAlerts -->|buildSOE| SOE_Event["SOE_Event_Object"]
        SOE_Event -->|enqueue| soeQueue["soeQueue"]
        soeQueue -->|insert| soeDataCollection["soeData"]
    end
```
Sources: [src/grafana_alert2event/grafana_alert2event.js:2-191](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L2-L191)

## Sequence of Events (SOE)

Every state change, limit violation, and alarm transition is captured as a permanent or rotating Sequence of Events record in the `soeData` collection.

* **Capped Collection:** `soeData` operates with bounded storage or time-based rotation to retain historical operational visibility.
* **Schema Attributes:** SOE documents record `tag`, `pointKey`, `group1`, `description`, `eventText`, `priority`, `timeTag`, `timeTagAtSource`, and `ack` status [src/grafana_alert2event/grafana_alert2event.js:170-184](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L170-L184).
* **Priority Handling:** Priorities range numerically (with lower numbers representing higher severity), directly influencing UI sorting, display filtering, and audible urgency.

Sources: [src/grafana_alert2event/grafana_alert2event.js:170-184](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L170-L184)

## Acknowledgment Workflow

Operators interact with active alarms via dedicated Web HMI viewer components (`AlarmsViewerPage.vue`, `TabularViewerPage.vue`, `EventsViewerPage.vue`) to acknowledge and clear alarm conditions [src/AdminUI/src/components/AlarmsViewerPage.vue:7-20](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue#L7-L20), [src/AdminUI/src/components/TabularViewerPage.vue:13-20](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L13-L20), [src/AdminUI/src/components/EventsViewerPage.vue:28-35](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue#L28-L35).

1. **Viewer Actions:** Operators select single alarms or execute "Ack All" (bound to shortcut `F8`) [src/AdminUI/src/components/AlarmsViewerPage.vue:7-10](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue#L7-L10).
2. **Access Control:** User roles are verified against security rights (`ackAlarms`, `ackEvents`) before command dispatch [src/AdminUI/src/components/AlarmsViewerPage.vue:7-8](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue#L7-L8).
3. **Database Update:** Acknowledgment requests update the alarm state fields (`ack`, `ackUser`, `timeTagAck`) in MongoDB collections.

Sources: [src/AdminUI/src/components/AlarmsViewerPage.vue:7-20](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/AlarmsViewerPage.vue#L7-L20), [src/AdminUI/src/components/TabularViewerPage.vue:13-20](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L13-L20), [src/AdminUI/src/components/EventsViewerPage.vue:28-35](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/EventsViewerPage.vue#L28-L35)

## Audible Notifications (Beep Mechanism)

The alarm beep subsystem alerts operators to unacknowledged high-priority conditions using a dedicated virtual point in `realtimeData` (`beepPointKey`, with `_id: -1`) [src/alarm_beep/alarm_beep.js:70](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L70).

* **`alarm_beep` Service:** The standalone background worker (`src/alarm_beep/alarm_beep.js`) polls the beep point status every `CHECK_PERIOD` (1000 ms) [src/alarm_beep/alarm_beep.js:21-23](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L21-L23). When `value !== 0`, it triggers periodic sound playback (`BEEP_PERIOD` = 3000 ms, adjusted by `beepType`) [src/alarm_beep/alarm_beep.js:21-23](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L21-L23), [src/alarm_beep/alarm_beep.js:128-138](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L128-L138).
* **Cross-Platform Audio:** On Windows, it invokes `sounder.exe` with configured WAV files; on Linux, it utilizes `/usr/bin/aplay` [src/alarm_beep/alarm_beep.js:31-65](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L31-L65).

**Diagram: Audible Alarm Control Space**
```mermaid
graph LR
    subgraph Code_Entity_Space
        alarm_beep_js["alarm_beep.js"] -->|findOne_-1| realtimeDataPoint["realtimeData_id_-1"]
        realtimeDataPoint -->|value_gt_zero| BeepFunction["Beep"]
    end

    subgraph Platform_Execution
        BeepFunction -->|win32| sounder_exe["sounder.exe"]
        BeepFunction -->|linux| aplay_bin["aplay"]
    end
```
Sources: [src/alarm_beep/alarm_beep.js:21-145](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L21-L145)

## Embedded Alarm Boxes

In addition to dedicated full-page viewers, the HMI Display Viewer incorporates an embedded real-time alarm summary component (`AlarmBoxPanel` in `sageAlarmBox.js`) [src/AdminUI/src/lib/sage/sageAlarmBox.js:27-124](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L27-L124).

* **Layout & Behavior:** Positioned at the top-right corner of the synoptic display, the box collapses to a compact view (~42 px) and expands on mouse hover (~150 px) to display currently active alarms for the active substation [src/AdminUI/src/lib/sage/sageAlarmBox.js:24-67](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L24-L67).
* **Interactivity:** Alarm rows are dynamically rendered and clickable, allowing operators to directly open point inspection and control dialogs [src/AdminUI/src/lib/sage/sageAlarmBox.js:86-105](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L86-L105).

Sources: [src/AdminUI/src/lib/sage/sageAlarmBox.js:27-124](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/lib/sage/sageAlarmBox.js#L27-L124)

## Alarm Suppression and Filtering

To prevent alarm flooding during major system events, several suppression and filtering mechanisms are available:
* **Alarm Disabling:** Specific tags can have alarm evaluation disabled via configuration flags.
* **Dynamic Group Filters:** Viewers filter alarms by station (`group1List`), bay, and priority chips with real-time unacknowledged/acknowledged badge counters [src/AdminUI/src/components/TabularViewerPage.vue:58-95](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L58-L95).

Sources: [src/AdminUI/src/components/TabularViewerPage.vue:58-95](https://github.com/riclolsen/json-scada/blob/master/src/AdminUI/src/components/TabularViewerPage.vue#L58-L95)

---
