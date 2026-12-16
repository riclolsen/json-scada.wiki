# Other Protocol Drivers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/OPC-DA-Client/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/AGENTS.md)
- [src/OPC-DA-Client/AsduReceiveHandler.cs](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/AsduReceiveHandler.cs)
- [src/OPC-DA-Client/Common_srv_cli.cs](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Common_srv_cli.cs)
- [src/OPC-DA-Client/MongoCommands.cs](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoCommands.cs)
- [src/OPC-DA-Client/MongoUpdate.cs](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoUpdate.cs)
- [src/OPC-DA-Client/OPC-DA-Client.sln](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/OPC-DA-Client.sln)
- [src/OPC-DA-Client/Program.cs](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs)
- [src/OPC-DA-Client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/README.md)
- [src/OPC-DA-Client/Redundancy.cs](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Redundancy.cs)
- [src/OPC-DA-Client/TagsCreation.cs](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/TagsCreation.cs)
- [src/camera-onvif/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/AGENTS.md)
- [src/camera-onvif/README.md](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/README.md)
- [src/camera-onvif/app-defs.js](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/app-defs.js)
- [src/camera-onvif/camera-utils.js](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/camera-utils.js)
- [src/camera-onvif/index.js](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js)
- [src/camera-onvif/package-lock.json](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/package-lock.json)
- [src/camera-onvif/package.json](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/package.json)
- [src/camera-onvif/redundancy.js](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/redundancy.js)
- [src/camera-onvif/stream-server.js](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/stream-server.js)
- [src/camera-onvif/test/camera-utils.test.js](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/test/camera-utils.test.js)
- [src/camera-onvif/test/lifecycle.test.js](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/test/lifecycle.test.js)

</details>



This section documents specialized protocol drivers and utility services within JSON-SCADA that cater to specific integration needs, including physical security and video streaming (ONVIF cameras), legacy Windows industrial automation (OPC-DA client and server), and auxiliary monitoring tools [src/camera-onvif/index.js:1-50](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L1-L50), [src/OPC-DA-Client/Program.cs:1-48](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs#L1-L48).

Sources: [src/camera-onvif/index.js:1-50](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L1-L50), [src/OPC-DA-Client/Program.cs:1-48](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs#L1-L48)

## 1. ONVIF Camera Client

The ONVIF driver provides integration with IP cameras supporting the ONVIF standard. It enables PTZ (Pan-Tilt-Zoom) control, camera status monitoring, and media stream management.

### Key Capabilities
- **PTZ Control**: Sends movement commands (Pan, Tilt, Zoom) to cameras via the ONVIF SOAP interface using `onvif/promises` `Cam` [src/camera-onvif/index.js:31](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L31).
- **Monitoring**: Tracks camera connectivity and status, updating the `realtimeData` collection.
- **Stream Conversion**: Facilitates RTSP-to-WebSocket MPEG stream conversion (`node-rtsp-stream`) for viewing video directly in web-based HMI displays [src/camera-onvif/index.js:3-6](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L3-L6), [src/camera-onvif/package.json:1-21](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/package.json#L1-L21).
- **Node.js Implementation**: Built using `onvif` and streaming packages [src/camera-onvif/package.json:1-21](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/package.json#L1-L21) and integrated into the JSON-SCADA ecosystem via standard configuration collections.

**Implementation Details**:
The driver uses `LoadConfig()` [src/camera-onvif/index.js:35](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L35) to connect to MongoDB and retrieve camera parameters. It utilizes `Log` [src/camera-onvif/index.js:34](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L34) for operational tracking. Redundancy is handled by `Redundancy` [src/camera-onvif/index.js:36](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L36).

Sources: [src/camera-onvif/index.js:1-50](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L1-L50), [src/camera-onvif/app-defs.js:1-25](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/app-defs.js#L1-L25), [src/camera-onvif/package.json:1-21](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/package.json#L1-L21)

### ONVIF Driver Data Flow & Code Entities

This diagram bridges natural language functional concepts to the specific Node.js code entities and modules within the ONVIF camera driver package.

Title: "ONVIF Driver Code Architecture"
```mermaid
graph TD
    subgraph "ConfigurationAndSetup"
        LC["LoadConfig index.js:35"]
        RED["Redundancy.Start redundancy.js"]
    end

    subgraph "CoreRuntimeLoop"
        SUP["superviseCameras index.js:195"]
        CAM_START["startCamera index.js:199"]
        CMD_PROC["processCommand index.js:170"]
    end

    subgraph "ExternalLibrariesAndAPIs"
        ONVIF_CAM["Cam onvif index.js:31"]
        RTSP_STREAM["StreamServer stream-server.js"]
    end

    subgraph "DatabaseCollections"
        CMD_Q["commandsQueue index.js:136"]
        CONN_C["protocolConnections index.js:137"]
    end

    CONN_C -->|"Loads Parameters"| LC
    LC -->|"Initializes"| RED
    RED -->|"Triggers State"| SUP
    SUP -->|"Spawns"| CAM_START
    CAM_START -->|"Instantiates"| ONVIF_CAM
    CAM_START -->|"Instantiates"| RTSP_STREAM
    CMD_Q -->|"ChangeStream Insert"| CMD_PROC
    CMD_PROC -->|"Executes PTZ/Snapshot"| ONVIF_CAM
```
Sources: [src/camera-onvif/index.js:31-199](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L31-L199)

### ONVIF Driver Configuration

#### Driver Instance Configuration
To enable the ONVIF driver, a document must be inserted into the `protocolDriverInstances` collection. This defines the driver's general behavior, logging level, and redundancy settings.

```javascript
db.protocolDriverInstances.insertOne({
    protocolDriver: "ONVIF",
    protocolDriverInstanceNumber: 1,
    enabled: true,
    logLevel: 1,
    nodeNames: ["mainNode"],
    activeNodeName: "mainNode",
    activeNodeKeepAliveTimeTag: new Date(),
    keepProtocolRunningWhileInactive: false
});
```
- `protocolDriver`: Must be `"ONVIF"` [src/camera-onvif/README.md:29-37](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/README.md#L29-L37).
- `protocolDriverInstanceNumber`: Unique identifier for the instance [src/camera-onvif/README.md:40](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/README.md#L40).
- `enabled`: Boolean to enable or disable the instance [src/camera-onvif/README.md:41](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/README.md#L41).
- `logLevel`: Controls the verbosity of logging (0=minimum, 1=basic, 2=detailed, 3=debug) [src/camera-onvif/README.md:42](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/README.md#L42).
- `nodeNames`: Array of node names where this instance can run, supporting redundancy [src/camera-onvif/README.md:43](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/README.md#L43).

Sources: [src/camera-onvif/README.md:1-90](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/README.md#L1-L90)

## 2. OPC-DA Client

The OPC-DA (Data Access) client driver is a C#/.NET implementation designed to interface with remote OPC-DA servers. It utilizes the `Technosoftware.DaAeHdaClient` library [src/OPC-DA-Client/Program.cs:28-29](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs#L28-L29) and runs primarily on Windows due to COM/DCOM dependencies.

### Implementation Details

The driver's core functionality revolves around processing data changes from OPC-DA servers and handling commands from MongoDB.

| Component | Responsibility |
| :--- | :--- |
| `MainClass.OnDataChangeEvent` | Callback for asynchronous data updates from the OPC server [src/OPC-DA-Client/AsduReceiveHandler.cs:30-31](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/AsduReceiveHandler.cs#L30-L31). It enqueues received values into `OPCDataQueue` [src/OPC-DA-Client/AsduReceiveHandler.cs:76](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/AsduReceiveHandler.cs#L76). |
| `MainClass.convertItemValue` | Maps OPC data types (e.g., `String`, `Byte[]`, `Double`) to JSON-SCADA compatible formats, extracting `value`, `valueString`, `valueJson`, `quality`, and `isDigital` [src/OPC-DA-Client/AsduReceiveHandler.cs:112-139](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/AsduReceiveHandler.cs#L112-L139). |
| `MainClass.ProcessMongoCmd` | Watches the `commandsQueue` collection via Change Streams for new commands. Valid commands are forwarded to the OPC server [src/OPC-DA-Client/MongoCommands.cs:34-60](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoCommands.cs#L34-L60). Commands older than 10 seconds or without a `timeTag` are marked as expired [src/OPC-DA-Client/MongoCommands.cs:98-137](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoCommands.cs#L98-L137). |
| `MainClass.ProcessMongo` | Dequeues `OPC_Value` objects from `OPCDataQueue` and performs bulk updates to the `realtimeData` collection in MongoDB [src/OPC-DA-Client/MongoUpdate.cs:35-51](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoUpdate.cs#L35-L51). It handles conversion of array types to `BsonArray` [src/OPC-DA-Client/MongoUpdate.cs:91-101](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoUpdate.cs#L91-L101). |
| `TagsCreation` | Automatically populates `realtimeData` by browsing the OPC server address space if `autoCreateTags` is enabled [src/OPC-DA-Client/TagsCreation.cs:1-141](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/TagsCreation.cs#L1-L141). |

Sources: [src/OPC-DA-Client/Program.cs:1-168](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs#L1-L168), [src/OPC-DA-Client/AsduReceiveHandler.cs:1-139](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/AsduReceiveHandler.cs#L1-L139), [src/OPC-DA-Client/MongoCommands.cs:1-139](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoCommands.cs#L1-L139), [src/OPC-DA-Client/MongoUpdate.cs:1-143](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoUpdate.cs#L1-L143), [src/OPC-DA-Client/TagsCreation.cs:1-141](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/TagsCreation.cs#L1-L141)

### OPC-DA Client Data Flow & Code Entities

This diagram illustrates the interaction between the OPC-DA Client driver, MongoDB collections, and an external OPC-DA server, highlighting specific C# class and method symbols.

Title: "OPC-DA Client Data Flow Architecture"
```mermaid
graph TD
    subgraph "MongoDBCollections"
        CQ["commandsQueue"]
        RTD["realtimeData"]
        PDI["protocolDriverInstances"]
        PC["protocolConnections"]
    end

    subgraph "OPCDAClientDriver"
        MAIN["MainClass.Main Program.cs:43"]
        PMC["MainClass.ProcessMongoCmd MongoCommands.cs:34"]
        PM["MainClass.ProcessMongo MongoUpdate.cs:35"]
        ODCE["MainClass.OnDataChangeEvent AsduReceiveHandler.cs:30"]
        OVAL["OPCDataQueue Common_srv_cli.cs:54"]
        OPCDA_CONN["OPCDA_connection Common_srv_cli.cs:73"]
    end

    subgraph "ExternalOPCServer"
        OPC_SERVER["TsCDaServer Connection"]
    end

    PDI -->|"Reads Config"| MAIN
    PC -->|"Reads Config"| MAIN
    MAIN -->|"Initializes"| OPCDA_CONN
    MAIN -->|"Starts Thread"| PMC
    MAIN -->|"Starts Thread"| PM

    CQ -->|"Change Stream Insert"| PMC
    PMC -->|"Valid Command"| OPCDA_CONN
    OPCDA_CONN -->|"Write Item"| OPC_SERVER

    OPC_SERVER -->|"Data Change Event"| ODCE
    ODCE -->|"Enqueue Value"| OVAL
    OVAL -->|"Dequeue Value"| PM
    PM -->|"Bulk Write Update"| RTD
```
Sources: [src/OPC-DA-Client/Program.cs:43-168](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs#L43-L168), [src/OPC-DA-Client/MongoCommands.cs:34-64](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoCommands.cs#L34-L64), [src/OPC-DA-Client/AsduReceiveHandler.cs:30-76](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/AsduReceiveHandler.cs#L30-L76), [src/OPC-DA-Client/MongoUpdate.cs:35-73](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/MongoUpdate.cs#L35-L73), [src/OPC-DA-Client/Common_srv_cli.cs:54-73](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Common_srv_cli.cs#L54-L73)

### Configuration

#### Driver Instance Configuration
An OPC-DA client instance is configured via a document in the `protocolDriverInstances` collection.

```javascript
db.protocolDriverInstances.insert({
    protocolDriver: "OPC-DA",
    protocolDriverInstanceNumber: 1,
    enabled: true,
    logLevel: 1,
    nodeNames: ["mainNode"],
    activeNodeName: "mainNode",
    activeNodeKeepAliveTimeTag: new Date(),
    keepProtocolRunningWhileInactive: false
});
```
- `protocolDriver`: Must be `"OPC-DA"` [src/OPC-DA-Client/README.md:18](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/README.md#L18).
- `protocolDriverInstanceNumber`: Unique identifier for the instance [src/OPC-DA-Client/README.md:19](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/README.md#L19).
- `enabled`: Controls if the instance is active [src/OPC-DA-Client/README.md:20](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/README.md#L20).

Sources: [src/OPC-DA-Client/README.md:12-37](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/README.md#L12-L37)

## 3. OPC-DA Server

The OPC-DA Server driver is a Windows-only .NET Framework plugin built for the Technosoftware OPC DA server. It exposes JSON-SCADA real-time data to legacy OPC DA clients.

### Implementation Details
- **ClassicNodeManager**: Registers tags as OPC-DA items based on `group1` matching connection `topics[]`.
- **Live Updates**: Runs a MongoDB change-stream thread to push real-time value changes to attached clients.
- **Write-Back**: Intercepts client writes (`origin == "command"`) and inserts them into the `commandsQueue` collection.

Sources: [src/OPC-DA-Client/Program.cs:1-48](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs#L1-L48)

## 4. Summary of Auxiliary Drivers

| Driver/Service | Language | Platform | Purpose |
| :--- | :--- | :--- | :--- |
| **ONVIF** | Node.js | Cross-platform | IP Camera PTZ and Stream monitoring [src/camera-onvif/index.js:3-8](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/index.js#L3-L8). |
| **OPC-DA Client** | C# | Windows | Legacy PLC integration via COM/DCOM [src/OPC-DA-Client/Program.cs:1-35](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs#L1-L35). |
| **OPC-DA Server** | C# | Windows | Exposes JSON-SCADA `realtimeData` tags as OPC-DA items. |

Sources: [src/camera-onvif/package.json:1-21](https://github.com/riclolsen/json-scada/blob/master/src/camera-onvif/package.json#L1-L21), [src/OPC-DA-Client/Program.cs:1-48](https://github.com/riclolsen/json-scada/blob/master/src/OPC-DA-Client/Program.cs#L1-L48)

---
