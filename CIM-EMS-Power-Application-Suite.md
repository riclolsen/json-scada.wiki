# CIM-EMS Power Application Suite

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/cim-ems/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/AGENTS.md)
- [src/cim-ems/CIM_EMS_PLAN.md](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/CIM_EMS_PLAN.md)
- [src/cim-ems/README.md](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/README.md)
- [src/cim-ems/cim_ems/__main__.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/__main__.py)
- [src/cim-ems/cim_ems/api.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/api.py)
- [src/cim-ems/cim_ems/bindings/store.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/bindings/store.py)
- [src/cim-ems/cim_ems/cache.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cache.py)
- [src/cim-ems/cim_ems/contingency.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/contingency.py)
- [src/cim-ems/cim_ems/cycle.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cycle.py)
- [src/cim-ems/cim_ems/estimation/__init__.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/estimation/__init__.py)
- [src/cim-ems/cim_ems/estimation/adapter.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/estimation/adapter.py)
- [src/cim-ems/cim_ems/estimation/synthetic.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/estimation/synthetic.py)
- [src/cim-ems/cim_ems/estimation/transfer.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/estimation/transfer.py)
- [src/cim-ems/cim_ems/publish.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/publish.py)
- [src/cim-ems/cim_ems/redundancy.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/redundancy.py)
- [src/cim-ems/cim_ems/results.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/results.py)
- [src/cim-ems/cim_ems/snapshot.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/snapshot.py)
- [src/cim-ems/tests/integration/test_cycle_estimation.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/integration/test_cycle_estimation.py)
- [src/cim-ems/tests/integration/test_estimation.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/integration/test_estimation.py)
- [src/cim-ems/tests/unit/test_contingency.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/unit/test_contingency.py)
- [src/cim-ems/tests/unit/test_robustness.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/unit/test_robustness.py)
- [src/server_realtime_auth/app/controllers/cimEms.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/cimEms.controller.js)

</details>



The **CIM-EMS** module brings Common Information Model (CIM) / Common Grid Model Exchange Standard (CGMES) network exchange and Energy Management System (EMS) power applications to JSON-SCADA [src/cim-ems/README.md:1-3](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/README.md#L1-L3). It acts as a standard protocol driver written in Python (`CIM-EMS`) that imports network models, builds operating states from live telemetry, executes advanced power applications (load flow, state estimation, and contingency analysis), publishes results as supervised JSON-SCADA points, and exports solved states [src/cim-ems/CIM_EMS_PLAN.md:7-17](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/CIM_EMS_PLAN.md#L7-L17).

This page provides a high-level parent overview of the CIM-EMS architecture. For detailed technical specifications, refer to the child pages:
- [Estimation and Contingency Cycle](/riclolsen/json-scada/wiki/Estimation-and-Contingency-Cycle) — Document the cycle runner, snapshot building, estimation adapters/transfer, results publication and redundancy
- [CIM Model Import and Tag Bindings](/riclolsen/json-scada/wiki/CIM-Model-Import-and-Tag-Bindings) — Explain CGMES model importing, topology processing, binding proposals, export tooling and the CimEmsTab admin interface

---

## Architecture and Component Overview

The CIM-EMS suite integrates Python-based power analysis engines (`pypowsybl` and `pandapower`) directly into the JSON-SCADA persistence and driver architecture [src/cim-ems/AGENTS.md:12-13](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/AGENTS.md#L12-L13). The driver process coordinates model revisions, live telemetry caching via MongoDB change streams, study cycles, and publication [src/cim-ems/AGENTS.md:47-59](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/AGENTS.md#L47-L59).

```mermaid
graph TD
    subgraph "Control Plane"
        A["CimEmsTab.vue"] --> B["cimEms.controller.js"]
        B --> C["cimStudyRequests"]
    end
    subgraph "Driver Runtime"
        D["__main__.py"] --> E["cache.py PointCache"]
        D --> F["cycle.py StudyCycle"]
        F --> G["snapshot.py SnapshotBuilder"]
        F --> H["publish.py ResultPublisher"]
    end
    subgraph "Storage & Data"
        I["realtimeData"] --> E
        H --> I
        C --> D
    end
```

Sources: [src/cim-ems/AGENTS.md:17-21](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/AGENTS.md#L17-L21), [src/cim-ems/cim_ems/__main__.py:1-5](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/__main__.py#L1-L5), [src/cim-ems/cim_ems/cycle.py:1-25](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cycle.py#L1-L25)

---

## 9.1. Estimation and Contingency Cycle

The study execution core coordinates the periodic or event-driven evaluation of power system models [src/cim-ems/AGENTS.md:50-53](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/AGENTS.md#L50-L53). Driven by `StudyCycle`, it snapshots telemetry from `PointCache`, applies topology changes, executes AC load flow via `pypowsybl`, runs state estimation adapters using `pandapower`, evaluates security/contingencies, and publishes results back to `realtimeData` [src/cim-ems/cim_ems/cycle.py:49-131](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cycle.py#L49-L131).

For detailed documentation on snapshot building, estimation adapters, residual reports, contingency screening, and active-node redundancy control, see [Estimation and Contingency Cycle](/riclolsen/json-scada/wiki/Estimation-and-Contingency-Cycle).

Sources: [src/cim-ems/cim_ems/cycle.py:1-131](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cycle.py#L1-L131), [src/cim-ems/AGENTS.md:50-59](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/AGENTS.md#L50-L59)

---

## 9.2. CIM Model Import and Tag Bindings

Model and binding lifecycle management bridges external CGMES zip packages (EQ, SSH, TP, SV profiles) with internal JSON-SCADA point addressing [src/cim-ems/README.md:94-112](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/README.md#L94-L112). The Admin UI component `CimEmsTab.vue` and backend controller `cimEms.controller.js` handle model versioning, upload processing, validation reporting, and binding proposals [src/cim-ems/AGENTS.md:17-18](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/AGENTS.md#L17-L18).

For detailed instructions on CGMES import validation, topology processing, measurement binding workflows, and export tooling, see [CIM Model Import and Tag Bindings](/riclolsen/json-scada/wiki/CIM-Model-Import-and-Tag-Bindings).

Sources: [src/cim-ems/README.md:94-112](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/README.md#L94-L112), [src/server_realtime_auth/app/controllers/cimEms.controller.js:18-24](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/cimEms.controller.js#L18-L24)

---
