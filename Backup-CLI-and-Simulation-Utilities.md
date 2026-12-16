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

The `backup-mongo` service is a Node.js command-line utility designed to export MongoDB collections into executable JavaScript scripts compatible with the `mongo` or `mongosh` shell tools [src/backup-mongo/backup-mongo.js:1-45](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/backup-mongo.js#L1-L45). It handles custom BSON types (via Extended JSON) and provides granular point-property restoration scripts.

### Implementation and Data Flow

The utility loads configuration parameters through `LoadConfig()` [src/backup-mongo/load-config.js:26-71](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/load-config.js#L26-L71), establishes a connection to MongoDB using configured TLS/auth options, and exports specific collections (`users`, `realtimeData`, `protocolConnections`, `iec61131Projects`, `iec61131ProjectHistory`) into the `output/` directory [src/backup-mongo/backup-mongo.js:56-203](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/backup-mongo.js#L56-L203).

```mermaid
graph TD
    A["LoadConfig()"] --> B["MongoClient.connect()"]
    B --> C["Query Collections: users, realtimeData, protocolConnections, iec61131Projects"]
    C --> D["EJSON / JSON Serialization"]
    D --> E["Generate output/*_insert.js & *_update.js scripts"]
```
Sources: [src/backup-mongo/backup-mongo.js:22-207](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/backup-mongo.js#L22-L207), [src/backup-mongo/load-config.js:26-71](https://github.com/riclolsen/json-scada/blob/master/src/backup-mongo/load-config.js#L26-L71)

---

## 2. HTTP Command-Line Interface (`jscli`)

The `jscli` utility is a Python-based command-line tool that communicates with `{json:scada}` REST APIs and microservices [src/jscli/jscli/cli.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/cli.py). It provides shortcuts (`src/jscli/jscli/shortcuts.py`) and HTTP wrapper routines (`src/jscli/jscli/http.py`) to inspect point status, inject commands, and manage system states directly from a terminal.

Sources: [src/jscli/README.md](https://github.com/riclolsen/json-scada/blob/master/src/jscli/README.md), [src/jscli/jscli/cli.py](https://github.com/riclolsen/json-scada/blob/master/src/jscli/jscli/cli.py)

---

## 3. Process and Electrical Simulation Utility (`demo_simul`)

The `demo_simul` service drives the `{json:scada}` demo database with a physically coherent electrical simulation model [src/demo_simul/index.js:1-8](https://github.com/riclolsen/json-scada/blob/master/src/demo_simul/index.js#L1-L8). It acts as a bridge between a mathematical power model (`PowerModel`) and the MongoDB backend.

### Architecture and Data Flow

The simulator loads supervised points from the `realtimeData` collection (excluding foreign drivers like CIM-EMS or UNDEFINED) [src/demo_simul/index.js:85-127](https://github.com/riclolsen/json-scada/blob/master/src/demo_simul/index.js#L85-L127). At each simulation step, it computes power flow states, generates point updates via `sourceDataUpdate()`, and writes them in batches back to MongoDB [src/demo_simul/index.js:130-203](https://github.com/riclolsen/json-scada/blob/master/src/demo_simul/index.js#L130-L203).

```mermaid
graph TD
    A["loadModel(db)"] --> B["PowerModel.build(docs)"]
    B --> C["simulationStep()"]
    C --> D["PowerModel.step(dt)"]
    D --> E["PowerModel.collectUpdates(now)"]
    E --> F["publishUpdates(db, updates)"]
    F --> G["Bulk Write realtimeData sourceDataUpdate"]
```
Sources: [src/demo_simul/index.js:1-218](https://github.com/riclolsen/json-scada/blob/master/src/demo_simul/index.js#L1-L218)

---

## 4. Grafana Alert-to-Event Webhook Bridge (`grafana_alert2event`)

The `grafana_alert2event` service provides an Express HTTP server that accepts webhook alert notifications from Grafana (supporting Unified Alerting >= 8 and legacy payloads) and converts them into JSON-SCADA SOE events, alarms, and state markers [src/grafana_alert2event/grafana_alert2event.js:1-120](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L1-L120).

### Request Handling and Authentication

Incoming HTTP requests are verified via HTTP Basic Authentication (`basicAuth`) [src/grafana_alert2event/grafana_alert2event.js:59-85](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L59-L85). Payloads are processed by `extractAlerts()` and enqueued into an in-memory queue (`soeQueue`) for persistence and alarm generation [src/grafana_alert2event/grafana_alert2event.js:98-189](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L98-L189).

```mermaid
graph TD
    A["Grafana Webhook Request"] --> B["basicAuth()"]
    B --> C["extractAlerts(req.body)"]
    C --> D["Map Labels & Annotations"]
    D --> E["Create SOE_Event Object"]
    E --> F["soeQueue.enqueue()"]
```
Sources: [src/grafana_alert2event/grafana_alert2event.js:1-192](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/grafana_alert2event.js#L1-L192), [src/grafana_alert2event/README.md:1-66](https://github.com/riclolsen/json-scada/blob/master/src/grafana_alert2event/README.md#L1-L66)

---

## 5. Alarm Beep and Sound Notification Service (`alarm_beep`)

The `alarm_beep` service monitors the active alarm state in MongoDB and triggers platform-dependent audio warnings (`sounder.exe` on Windows or `aplay` on Linux) when unacknowledged or active alarms are present [src/alarm_beep/alarm_beep.js:1-65](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L1-L65).

### Polling Loop

The worker periodically queries the special sentinel point (`beepPointKey = -1`) in the `realtimeData` collection [src/alarm_beep/alarm_beep.js:70-145](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L70-L145). If `value` is non-zero, it executes `Beep()` at intervals determined by `beepType` [src/alarm_beep/alarm_beep.js:127-142](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L127-L142).

Sources: [src/alarm_beep/alarm_beep.js:1-201](https://github.com/riclolsen/json-scada/blob/master/src/alarm_beep/alarm_beep.js#L1-L201)
