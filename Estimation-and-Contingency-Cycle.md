# Estimation and Contingency Cycle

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



### Purpose and Scope
This document details the operational mechanics of the CIM-EMS cycle runner (`StudyCycle`), snapshot acquisition, state estimation adapters, transfer mechanisms, result publication to MongoDB (`realtimeData`), and active-standby redundancy arbitration within the JSON-SCADA CIM/CGMES Power Application Suite.

Sources: [src/cim-ems/CIM_EMS_PLAN.md:1-128](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/CIM_EMS_PLAN.md#L1-L128), [src/cim-ems/AGENTS.md:1-59](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/AGENTS.md#L1-L59), [src/cim-ems/cim_ems/cycle.py:1-131](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cycle.py#L1-L131), [src/cim-ems/cim_ems/__main__.py:1-156](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/__main__.py#L1-L156)

---

## Driver Entry Point and Cycle Orchestration

The CIM-EMS protocol driver executes as a standalone Python process managed via entry point scripts or system supervisors (`src/cim-ems/cim_ems/__main__.py`). The main loop discovers enabled protocol connections for a given instance, monitors binding or model revision changes via `revision_sig`, and instantiates a `StudyCycle` object for each active network configuration.

```mermaid
graph TD
    subgraph "Natural Language & Code Space"
        A["Driver Entry Point"] --> B["cim_ems/__main__.py:main()"]
        B --> C["cim_ems/redundancy.py:Redundancy"]
        B --> D["cim_ems/cache.py:PointCache"]
        B --> E["cim_ems/cycle.py:StudyCycle"]
        E --> F["cim_ems/publish.py:ResultPublisher"]
    end
```
*Figure 1: Architectural mapping of driver runtime processes to code components.*

Sources: [src/cim-ems/cim_ems/__main__.py:28-138](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/__main__.py#L28-L138), [src/cim-ems/cim_ems/cycle.py:49-131](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cycle.py#L49-L131), [src/cim-ems/cim_ems/redundancy.py:31-113](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/redundancy.py#L31-L113)

---

## Snapshot Building and In-Memory Caching

Telemetry values used in network analysis are maintained via a low-latency MongoDB change stream managed by `PointCache` (`src/cim-ems/cim_ems/cache.py`). The change stream optimizes filtering stages so that only updates to bound protocol points bypass database overheads, dropping irrelevant document writes before inspection.

```mermaid
graph TD
    subgraph "Code Entity Space: PointCache Pipeline"
        P1["realtimeData Collection"] --> P2["PointCache.pipeline()"]
        P2 --> P3["PointCache.full_load()"]
        P3 --> P4["PointCache.apply()"]
        P4 --> P5["SnapshotBuilder.build()"]
    end
```
*Figure 2: Data pipeline from raw database updates to snapshot assembly.*

Sources: [src/cim-ems/cim_ems/cache.py:84-151](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cache.py#L84-L151), [src/cim-ems/cim_ems/cycle.py:88-102](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cycle.py#L88-L102)

---

## Estimation Adapters and Model Transfer

When state estimation is active, network topologies and solved load flow states from `pypowsybl` are converted into an internal representation compatible with `pandapower` via `est_transfer.to_pandapower` (`src/cim-ems/cim_ems/estimation/transfer.py`). This transfer routine maps buses, lines, transformers, and generation injections while preserving physical slack bus designations.

```mermaid
graph TD
    subgraph "Code Entity Space: Estimation Transfer"
        T1["pypowsybl.network.Network"] --> T2["est_transfer.to_pandapower()"]
        T2 --> T3["pandapower.pandapowerNet"]
        T3 --> T4["est_adapter.run_estimation()"]
    end
```
*Figure 3: Transfer mapping flow from PowSyBl network structures to Pandapower estimators.*

Sources: [src/cim-ems/cim_ems/estimation/transfer.py:39-75](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/estimation/transfer.py#L39-L75), [src/cim-ems/cim_ems/cycle.py:123-124](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cycle.py#L123-L124)

---

## Results Publication and Redundancy Control

Calculated load flow, state estimation, and contingency metrics are published back to MongoDB through `ResultPublisher` (`src/cim-ems/cim_ems/publish.py`). Results are written to the `sourceDataUpdate` field of auto-created supervised points (`origin: "supervised"`), ensuring they flow through standard alarm, SOE, and historian subsystems without duplicate processing.

| Component | Class Name | File Path | Role |
| :--- | :--- | :--- | :--- |
| Publisher | `ResultPublisher` | `src/cim-ems/cim_ems/publish.py` | Manages automatic point creation and `sourceDataUpdate` writes |
| Redundancy | `Redundancy` | `src/cim-ems/cim_ems/redundancy.py` | Handles active-standby leadership arbitration and keep-alive heartbeats |
| Cache | `PointCache` | `src/cim-ems/cim_ems/cache.py` | Maintains an in-memory view of bound analog/digital telemetry |

Sources: [src/cim-ems/cim_ems/publish.py:62-130](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/publish.py#L62-L130), [src/cim-ems/cim_ems/redundancy.py:31-113](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/redundancy.py#L31-L113), [src/cim-ems/cim_ems/cache.py:49-151](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cache.py#L49-L151)

---
