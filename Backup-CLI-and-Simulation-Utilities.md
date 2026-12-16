# Backup, CLI and Simulation Utilities

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/OPC-UA-Server/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/OPC-UA-Server/load-config.js)
- [src/alarm_beep/alarm_beep.js](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js)
- [src/alarm_beep/package.json](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/package.json)
- [src/backup-mongo/README.md](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/README.md)
- [src/backup-mongo/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/app-defs.js)
- [src/backup-mongo/backup-mongo.js](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/backup-mongo.js)
- [src/backup-mongo/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/load-config.js)
- [src/backup-mongo/package.json](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/package.json)
- [src/backup-mongo/simple-logger.js](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/simple-logger.js)
- [src/carbone-reports/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/carbone-reports/load-config.js)
- [src/config_server_for_excel/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/config_server_for_excel/load-config.js)
- [src/cs_custom_processor/README.md](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/README.md)
- [src/cs_custom_processor/package.json](https://github.com/riclolsen/json-scada/blob/master/src/cs_custom_processor/package.json)
- [src/cs_data_processor/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/cs_data_processor/load-config.js)
- [src/demo_simul/index.js](https://github.com/riclolsen/json-scada/blob/master/src/demo_simul/index.js)
- [src/demo_simul/package.json](https://github.com/riclolsen/json-scada/blob/master/src/demo_simul/package.json)
- [src/grafana_alert2event/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/AGENTS.md)
- [src/grafana_alert2event/README.md](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/README.md)
- [src/grafana_alert2event/grafana_alert2event.js](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js)
- [src/grafana_alert2event/package.json](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/package.json)
- [src/jscli/.gitignore](https://github.com/riclolsen/json-scada/blob/master/src/jscli/.gitignore)
- [src/jscli/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/jscli/AGENTS.md)
- [src/jscli/README.md](https://github.com/riclolsen/json-scada/blob/master/src/jscli/README.md)
- [src/jscli/jscli/__init__.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/__init__.py)
- [src/jscli/jscli/cli.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/cli.py)
- [src/jscli/jscli/formats.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/formats.py)
- [src/jscli/jscli/http.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/http.py)
- [src/jscli/jscli/shortcuts.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/shortcuts.py)
- [src/mqtt-sparkplug/load-config.js](https://github.com/riclolsen/json-scada/blob/master/src/mqtt-sparkplug/load-config.js)

</details>



## Purpose and Scope

This page documents the auxiliary backup, command-line interface (CLI), and simulation utilities in the `{json:scada}` ecosystem. These services support project maintenance, administrative operations, system simulation, and external third-party integrations like Grafana alerting.

---

## 1. MongoDB Backup Utility (`backup-mongo`)

The `backup-mongo` service is a Node.js command-line utility designed to export MongoDB collections into executable JavaScript scripts compatible with the `mongo` or `mongosh` shell tools [src/backup-mongo/backup-mongo.js:1-45](). It handles custom BSON types (via Extended JSON) and provides granular point-property restoration scripts.

### Implementation and Data Flow

The utility loads configuration parameters through `LoadConfig()` [src/backup-mongo/load-config.js:26-71](), establishes a connection to MongoDB using configured TLS/auth options, and exports specific collections (`users`, `realtimeData`, `protocolConnections`, `iec61131Projects`, `iec61131ProjectHistory`) into the `output/` directory [src/backup-mongo/backup-mongo.js:56-203]().

```mermaid
graph TD
    A["LoadConfig() [src/backup-mongo/load-config.js:26-71]()"] --> B["MongoClient.connect() [src/backup-mongo/backup-mongo.js:64-67]()"]
    B --> C["Query Collections: users, realtimeData, protocolConnections, iec61131Projects"]
    C --> D["EJSON / JSON Serialization [src/backup-mongo/backup-mongo.js:195-201]()"]
    D --> E["Generate output/*_insert.js & *_update.js scripts [src/backup-mongo/backup-mongo.js:77-157]()"]

    sub5["Sources: src/backup-mongo/backup-mongo.js:22-207, src/backup-mongo/load-config.js:26-71"]
    style sub5 fill:none,stroke:none,stroke-width:0px
```
Sources: `src/backup-mongo/backup-mongo.js:22-207`, `src/backup-mongo/load-config.js:26-71`

---

## 2. HTTP Command-Line Interface (`jscli`)

The `jscli` utility is a Python-based command-line tool that communicates with `{json:scada}` REST APIs and microservices [src/jscli/jscli/cli.py](). It provides shortcuts (`src/jscli/jscli/shortcuts.py`) and HTTP wrapper routines (`src/jscli/jscli/http.py`) to inspect point status, inject commands, and manage system states directly from a terminal.

Sources: `src/jscli/README.md`, `src/jscli/jscli/cli.py`

---

## 3. Process and Electrical Simulation Utility (`demo_simul`)

The `demo_simul` service drives the `{json:scada}` demo database with a physically coherent electrical simulation model [src/demo_simul/index.js:1-8](). It acts as a bridge between a mathematical power model (`PowerModel`) and the MongoDB backend.

### Architecture and Data Flow

The simulator loads supervised points from the `realtimeData` collection (excluding foreign drivers like CIM-EMS or UNDEFINED) [src/demo_simul/index.js:85-127](). At each simulation step, it computes power flow states, generates point updates via `sourceDataUpdate()`, and writes them in batches back to MongoDB [src/demo_simul/index.js:130-203]().

```mermaid
graph TD
    A["loadModel(db) [src/demo_simul/index.js:102-127]()"] --> B["PowerModel.build(docs) [src/demo_simul/index.js:122]()"]
    B --> C["simulationStep() [src/demo_simul/index.js:181-215]()"]
    C --> D["PowerModel.step(dt) [src/demo_simul/index.js:191]()"]
    D --> E["PowerModel.collectUpdates(now) [src/demo_simul/index.js:192]()"]
    E --> F["publishUpdates(db, updates) [src/demo_simul/index.js:157-177]()"]
    F --> G["Bulk Write realtimeData sourceDataUpdate [src/demo_simul/index.js:159-176]()"]

    sub6["Sources: src/demo_simul/index.js:102-215"]
    style sub6 fill:none,stroke:none,stroke-width:0px
```
Sources: `src/demo_simul/index.js:1-218`

---

## 4. Grafana Alert-to-Event Webhook Bridge (`grafana_alert2event`)

The `grafana_alert2event` service provides an Express HTTP server that accepts webhook alert notifications from Grafana (supporting Unified Alerting >= 8 and legacy payloads) and converts them into JSON-SCADA SOE events, alarms, and state markers [src/grafana_alert2event/grafana_alert2event.js:1-120]().

### Request Handling and Authentication

Incoming HTTP requests are verified via HTTP Basic Authentication (`basicAuth`) [src/grafana_alert2event/grafana_alert2event.js:59-85](). Payloads are processed by `extractAlerts()` and enqueued into an in-memory queue (`soeQueue`) for persistence and alarm generation [src/grafana_alert2event/grafana_alert2event.js:98-189]().

```mermaid
graph TD
    A["Grafana Webhook Request [src/grafana_alert2event/grafana_alert2event.js:119]()"] --> B["basicAuth() [src/grafana_alert2event/grafana_alert2event.js:59-85]()"]
    B --> C["extractAlerts(req.body) [src/grafana_alert2event/grafana_alert2event.js:98-116]()"]
    C --> D["Map Labels & Annotations [src/grafana_alert2event/grafana_alert2event.js:134-168]()"]
    D --> E["Create SOE_Event Object [src/grafana_alert2event/grafana_alert2event.js:170-184]()"]
    E --> F["soeQueue.enqueue() [src/grafana_alert2event/grafana_alert2event.js:185-189]()"]

    sub7["Sources: src/grafana_alert2event/grafana_alert2event.js:59-191"]
    style sub7 fill:none,stroke:none,stroke-width:0px
```
Sources: `src/grafana_alert2event/grafana_alert2event.js:1-192`, `src/grafana_alert2event/README.md:1-67`

---

## 5. Alarm Beep and Sound Notification Service (`alarm_beep`)

The `alarm_beep` service monitors the active alarm state in MongoDB and triggers platform-dependent audio warnings (`sounder.exe` on Windows or `aplay` on Linux) when unacknowledged or active alarms are present [src/alarm_beep/alarm_beep.js:1-65]().

### Polling Loop

The worker periodically queries the special sentinel point (`beepPointKey = -1`) in the `realtimeData` collection [src/alarm_beep/alarm_beep.js:70-145](). If `value` is non-zero, it executes `Beep()` at intervals determined by `beepType` [src/alarm_beep/alarm_beep.js:127-142]().

Sources: `src/alarm_beep/alarm_beep.js:1-201`
