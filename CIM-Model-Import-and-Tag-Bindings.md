# CIM Model Import and Tag Bindings

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/cim-ems/.gitignore](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/.gitignore)
- [src/cim-ems/cim_ems/__main__.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/__main__.py)
- [src/cim-ems/cim_ems/api.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/api.py)
- [src/cim-ems/cim_ems/bindings/__init__.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/bindings/__init__.py)
- [src/cim-ems/cim_ems/bindings/model.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/bindings/model.py)
- [src/cim-ems/cim_ems/bindings/proposal.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/bindings/proposal.py)
- [src/cim-ems/cim_ems/bindings/store.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/bindings/store.py)
- [src/cim-ems/cim_ems/cache.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/cache.py)
- [src/cim-ems/cim_ems/export.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/export.py)
- [src/cim-ems/cim_ems/models/importer.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/models/importer.py)
- [src/cim-ems/cim_ems/publish.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/publish.py)
- [src/cim-ems/cim_ems/redundancy.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/redundancy.py)
- [src/cim-ems/cim_ems/synthetic.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/synthetic.py)
- [src/cim-ems/cim_ems/topology.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/cim_ems/topology.py)
- [src/cim-ems/tests/integration/test_conformity.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/integration/test_conformity.py)
- [src/cim-ems/tests/integration/test_replay.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/integration/test_replay.py)
- [src/cim-ems/tests/unit/test_analog_proposal.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/unit/test_analog_proposal.py)
- [src/cim-ems/tests/unit/test_bindings_snapshot_topology.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/unit/test_bindings_snapshot_topology.py)
- [src/cim-ems/tests/unit/test_robustness.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tests/unit/test_robustness.py)
- [src/cim-ems/tools/bindings_admin.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tools/bindings_admin.py)
- [src/cim-ems/tools/fetch_test_models.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tools/fetch_test_models.py)
- [src/cim-ems/tools/import_model.py](https://github.com/riclolsen/json-scada/blob/master/src/cim-ems/tools/import_model.py)
- [src/server_realtime_auth/app/controllers/cimEms.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/cimEms.controller.js)

</details>



### Purpose and Scope
This document covers the Common Information Model (CIM) / Common Grid Model Exchange Standard (CGMES) integration layer within the JSON-SCADA CIM-EMS module. It details model import pipelines, network topology processing, automated measurement binding proposals, model export tooling with round-trip validation, and the administrative interface (`CimEmsTab`) backed by `server_realtime_auth` and driver APIs.

---

### 1. CGMES Model Import and Validation Pipeline
The CIM-EMS module ingests CGMES 2.4.15 package archives (zip files) containing XML profiles (EQ, SSH, SV, TP). Version detection and ingestion are handled using PyPowSyBl bindings [src/cim-ems/cim_ems/models/importer.py:60-86]().

Pinned parameters are applied during import to disable boundary conversion and node-breaker to bus-breaker simplification, ensuring structural fidelity [src/cim-ems/cim_ems/models/importer.py:12-16](). 

```mermaid
graph TD
    A["CGMES Zip Package"] --> B["detect_cgmes_version(path)"]
    B --> C["import_cgmes(path, IMPORT_PARAMETERS)"]
    C --> D["_tables(net) Extraction"]
    D --> E["validate(net, run_load_flow)"]
    E --> F["ValidationReport Structure"]
    F --> G["mstore.register_import(...)"]

    subtitles
    style A fill:none
    style G fill:none
```
Sources: `src/cim-ems/cim_ems/models/importer.py`

The validation routine (`validate`) inspects the loaded network for unsupported component classes (e.g., VSC converters, 3-winding transformers), zero-impedance lines/transformers, synchronous component islands, and executes a base-case AC load flow using `pypowsybl.loadflow.run_ac` [src/cim-ems/cim_ems/models/importer.py:108-151]().

Sources: `src/cim-ems/cim_ems/models/importer.py`

---

### 2. Topology Processing and Network Representation
Loaded network objects are accessed through PyPowSyBl table extractors (`_tables`) mapping substations, voltage levels, lines, transformers, switches, generators, and loads [src/cim-ems/cim_ems/models/importer.py:89-105](). 

Topology analysis evaluates bus connectivity, open/closed switch statuses, and islanding counts across synchronous components [src/cim-ems/cim_ems/models/importer.py:133-136](). These network structures provide the underlying state matrices required for subsequent state estimation and power flow calculations.

Sources: `src/cim-ems/cim_ems/models/importer.py`, `src/cim-ems/cim_ems/bindings/proposal.py`

---

### 3. Binding Proposals and Versioned Storage
Binding proposals automatically associate real-time SCADA points (`realtimeData`) with CIM network elements (such as switches and analog measurements). 

#### Tokenization and Scoring
Tag descriptions and identifiers are tokenized using `tokens(text)` which extracts lower-case alphanumeric sub-parts and whole-word markers [src/cim-ems/cim_ems/bindings/proposal.py:20-27](). Matching utilizes the Dice coefficient with order-aware boost criteria (`_best`) to score candidate tags against equipment labels [src/cim-ems/cim_ems/bindings/proposal.py:30-107]().

```mermaid
graph TD
    A["candidate_tags(db)"] --> B["propose_switches(net, tags)"]
    A --> C["propose_analogs(net, tags)"]
    B --> D["_best(label, digital)"]
    C --> E["_best(label, analog)"]
    D --> F["_assign(prop, best, make)"]
    E --> F
    F --> G["Binding Proposal Artifact"]

    subtitles
    style A fill:none
    style G fill:none
```
Sources: `src/cim-ems/cim_ems/bindings/proposal.py`

#### Versioned Binding Storage
Approved or proposed bindings are stored as versioned document sets in the `cimMeasurementBindings` collection [src/cim-ems/cim_ems/bindings/store.py:1-13]() via `save_revision(db, model_id, bindings, user)` [src/cim-ems/cim_ems/bindings/store.py:13-33](). Revisions prevent empty binding submissions [src/cim-ems/cim_ems/bindings/store.py:19-20]() and filter out circular dependencies where CIM-EMS output points feed back into the estimator (`drop_own_points`) [src/cim-ems/cim_ems/bindings/store.py:64-71]().

Sources: `src/cim-ems/cim_ems/bindings/proposal.py`, `src/cim-ems/cim_ems/bindings/store.py`

---

### 4. Export Tooling and Round-Trip Validation
The module supports exporting network models back into CGMES format via `export_cgmes` [src/cim-ems/cim_ems/export.py:20-22]() using profile parameters `EQ,SSH,SV,TP` [src/cim-ems/cim_ems/export.py:14-17]().

Round-trip fidelity testing (`round_trip`) exports the network, re-imports it, runs load flow calculations on both models, and compares element counts, switch states, active power ($P$), and reactive power ($Q$) values against defined tolerances [src/cim-ems/cim_ems/export.py:35-80](). Boundary files from source packages are preserved during round-trips via `_add_boundary` [src/cim-ems/cim_ems/export.py:27-33]().

Sources: `src/cim-ems/cim_ems/export.py`

---

### 5. CimEmsTab Admin Interface and Study Requests
The administrative interface backend (`cimEms.controller.js`) handles model management, binding revisions, artifact tracking, and asynchronous study requests (`cimStudyRequests`) [src/server_realtime_auth/app/controllers/cimEms.controller.js:18-41]().

```mermaid
graph TD
    A["Admin UI CimEmsTab"] --> B["cimEms.controller.js"]
    B --> C["insertRequest(req, type, params)"]
    C --> D["cimStudyRequests Collection"]
    D --> E["api.process_pending(...)"]
    E --> F["Study Execution / Importer / Proposer"]
    F --> G["Results / Artifacts Bucket"]

    subtitles
    style A fill:none
    style G fill:none
```
Sources: `src/server_realtime_auth/app/controllers/cimEms.controller.js`, `src/cim-ems/cim_ems/api.py`

#### Request Routing and Security
All administrative endpoints require authentication (`checkToken`) and authorization (`hasCimEngineering`) for mutation actions [src/server_realtime_auth/app/controllers/cimEms.controller.js:22-23](). Supported request actions include `activate`, `rollback`, `proposeBindings`, `listElements`, `saveBindings`, and `rerun` [src/server_realtime_auth/app/controllers/cimEms.controller.js:49-56](). Pending request queues are rate-limited per user (`MAX_PENDING_PER_USER`) to prevent driver overload [src/server_realtime_auth/app/controllers/cimEms.controller.js:125-156]().

Sources: `src/server_realtime_auth/app/controllers/cimEms.controller.js`, `src/cim-ems/cim_ems/api.py`

---
