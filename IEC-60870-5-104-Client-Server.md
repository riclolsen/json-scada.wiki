# IEC 60870-5-104 Client/Server

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/iec60870-5/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/AGENTS.md)
- [src/iec60870-5/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md)
- [src/iec60870-5/cmd/iec101client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec101client/README.md)
- [src/iec60870-5/cmd/iec101client/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec101client/main.go)
- [src/iec60870-5/cmd/iec101server/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec101server/README.md)
- [src/iec60870-5/cmd/iec101server/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec101server/main.go)
- [src/iec60870-5/cmd/iec103client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec103client/README.md)
- [src/iec60870-5/cmd/iec103client/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec103client/main.go)
- [src/iec60870-5/cmd/iec104client/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/README.md)
- [src/iec60870-5/cmd/iec104client/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/main.go)
- [src/iec60870-5/cmd/iec104server/README.md](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104server/README.md)
- [src/iec60870-5/cmd/iec104server/main.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104server/main.go)
- [src/iec60870-5/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/go.mod)
- [src/iec60870-5/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/go.sum)
- [src/iec60870-5/internal/cliapp/ack_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/cliapp/ack_test.go)
- [src/iec60870-5/internal/cliapp/engine.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/cliapp/engine.go)
- [src/iec60870-5/internal/conv/decode.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/conv/decode.go)
- [src/iec60870-5/internal/conv/decode_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/conv/decode_test.go)
- [src/iec60870-5/internal/conv/types.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/conv/types.go)
- [src/iec60870-5/internal/model/model.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/model/model.go)
- [src/iec60870-5/internal/model/u32.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/model/u32.go)
- [src/iec60870-5/internal/model/u32_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/model/u32_test.go)
- [src/iec60870-5/internal/srvapp/autotag.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/autotag.go)
- [src/iec60870-5/internal/srvapp/commands.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/commands.go)
- [src/iec60870-5/internal/srvapp/commands_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/commands_test.go)
- [src/iec60870-5/internal/srvapp/engine.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/engine.go)
- [src/iec60870-5/internal/srvapp/interrogation.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/interrogation.go)
- [src/iec60870-5/internal/srvapp/refuse_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/refuse_test.go)
- [src/iec60870-5/internal/tlsutil/tlsutil.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/tlsutil/tlsutil.go)
- [src/iec60870-5/test/loopback104_test.go](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/test/loopback104_test.go)

</details>



The IEC 60870-5-104 protocol driver in JSON-SCADA is a high-performance Go implementation built upon the `go-iecp5` library [src/iec60870-5/README.md:1-6](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L1-L6). It supports both Client (Master) and Server (Slave/Outstation) modes, allowing seamless integration with traditional remote terminal units (RTUs), programmable logic controllers (PLCs), and third-party SCADA systems [src/iec60870-5/README.md:1-18](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L1-L18). Additionally, the driver suite encompasses serial-based IEC 60870-5-101 drivers and the IEC 60870-5-103 protocol driver for protection relays [src/iec60870-5/README.md:1-18](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L1-L18).

Sources: [src/iec60870-5/README.md:1-18](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L1-L18)

## Architecture and Data Flow

The driver operates as a standalone Go process that interfaces directly with MongoDB to synchronize real-time data, configuration parameters, and command queues [src/iec60870-5/README.md:3-10](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L3-L10). It utilizes MongoDB Change Streams to asynchronously detect control actions and propagates incoming ASDUs from remote endpoints into the `realtimeData` collection [src/iec60870-5/README.md:3-10](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L3-L10).

### Driver-to-Code Mapping
The diagram below bridges high-level architectural concepts with the underlying Go code structures and MongoDB collections.

Protocol to Code Mapping
```mermaid
graph TD
    subgraph "MongoDB_Space"
        PC["protocolConnections"]
        PDI["protocolDriverInstances"]
        CQ["commandsQueue"]
        RTD["realtimeData"]
    end

    subgraph "IEC_104_Client_Process [iec104client]"
        MainClient["main.go"]
        CLIAPP_Engine["cliapp.Engine"]
        CLIAPP_Conn["cliapp.Conn"]
        CS104_Client["cs104.Client"]
        CLI_Handler["cliHandler"]
    end

    subgraph "IEC_104_Server_Process [iec104server]"
        MainServer["main.go"]
        SRVAPP_Engine["srvapp.Engine"]
        SRVAPP_Conn["srvapp.Conn"]
        CS104_Server["cs104.Server"]
        SRV_Handler["srvHandler"]
    end

    PDI -->|"Configures"| MainClient
    PDI -->|"Configures"| MainServer
    PC -->|"Defines"| CLIAPP_Conn
    PC -->|"Defines"| SRVAPP_Conn

    MainClient -->|"Initializes"| CLIAPP_Engine
    CLIAPP_Engine -->|"Manages"| CLIAPP_Conn
    CLIAPP_Conn -->|"Wraps"| CS104_Client
    CS104_Client -->|"Uses Callbacks"| CLI_Handler
    CLI_Handler -->|"Decodes ASDU & Enqueues"| CLIAPP_Engine
    CLIAPP_Engine -->|"Writes to"| RTD
    CQ -->|"Watched by"| CLIAPP_Engine
    CLIAPP_Engine -->|"Sends Commands via"| CS104_Client

    MainServer -->|"Initializes"| SRVAPP_Engine
    SRVAPP_Engine -->|"Manages"| SRVAPP_Conn
    SRVAPP_Conn -->|"Wraps"| CS104_Server
    CS104_Server -->|"Uses Callbacks"| SRV_Handler
    SRV_Handler -->|"Handles Commands & Interrogations"| SRVAPP_Engine
    SRVAPP_Engine -->|"Writes Commands to"| CQ
    RTD -->|"Change Stream Watched by"| SRVAPP_Engine
    SRVAPP_Engine -->|"Sends ASDUs via"| CS104_Server
```
Sources: [src/iec60870-5/cmd/iec104client/main.go:23-50](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/main.go#L23-L50), [src/iec60870-5/cmd/iec104server/README.md:10-22](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104server/README.md#L10-L22), [src/iec60870-5/internal/cliapp/engine.go:51-73](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/cliapp/engine.go#L51-L73), [src/iec60870-5/internal/srvapp/commands.go:104-123](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/commands.go#L104-L123)

## Client Mode Implementation

In Client mode, executed via the `iec104client` binary [src/iec60870-5/README.md:13](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L13), the driver establishes TCP/IP (or TLS-encrypted) connections to remote IEC 104 outstations. It manages station initialization, periodic polling, and command dispatching.

### Key Implementation Details
*   **ASDU Handling & Decoding**: The `cliHandler` struct adapts `go-iecp5` callback functions to the shared processing engine [src/iec60870-5/cmd/iec104client/main.go:94-98](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/main.go#L94-L98). Incoming ASDUs are decoded via `conv.Decode` and queued into `cliapp.Engine` [src/iec60870-5/cmd/iec104client/main.go:130-137](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/main.go#L130-L137).
*   **Link Addressing**: Protocol parameters such as `sizeOfCOT` (Cause of Transmission), `sizeOfCA` (Common Address), and `sizeOfIOA` (Information Object Address) govern packet encoding and decoding boundaries [src/iec60870-5/cmd/iec104client/README.md:55-57](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/README.md#L55-L57).
*   **Command Execution & SBO**: Commands from the `commandsQueue` are processed by `cliapp.Engine` [src/iec60870-5/internal/cliapp/engine.go:51-73](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/cliapp/engine.go#L51-L73). Select-Before-Operate (SBO) workflows are supported by caching the execution command twin and dispatching it upon receiving positive select confirmation [src/iec60870-5/internal/cliapp/engine.go:51-73](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/cliapp/engine.go#L51-L73), [src/iec60870-5/cmd/iec104client/main.go:139-150](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/main.go#L139-L150).
*   **Dual-Server Failover**: The driver supports up to two IP addresses (`ipAddresses[0]` and `[1]`). On connection loss, the driver automatically fails over to the alternative address [src/iec60870-5/README.md:106-107](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L106-L107), [src/iec60870-5/cmd/iec104client/README.md:48-49](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/README.md#L48-L49).
*   **Auto-Tag Creation**: When `autoCreateTags` is enabled, the driver automatically provisions new `realtimeData` entries on the first received value for unknown `{CA, IOA}` pairs, while preloading existing addresses to prevent duplicates [src/iec60870-5/internal/cliapp/engine.go:186-210](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/cliapp/engine.go#L186-L210).

### Configuration Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `protocolSourceCommonAddress` (CA) | U32 | Common address of the ASDU station [src/iec60870-5/README.md:96-104](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L96-L104) |
| `protocolSourceObjectAddress` (IOA) | U32 | Information object address (point ID) [src/iec60870-5/README.md:96-104](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L96-L104) |
| `giInterval` | Double | Period in seconds for General Interrogation [src/iec60870-5/cmd/iec104client/README.md:79](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/README.md#L79) |
| `testCommandInterval` | Double | Interval in seconds for test command transmission (0 to disable) [src/iec60870-5/cmd/iec104client/README.md:80](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/README.md#L80) |
| `timeSyncInterval` | Double | Interval in seconds for clock synchronization [src/iec60870-5/cmd/iec104client/README.md:81](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/README.md#L81) |
| `k`, `w`, `t0`, `t1`, `t2`, `t3` | Double | Standard IEC 60870-5-104 transport layer parameters [src/iec60870-5/cmd/iec104client/README.md:85-90](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/README.md#L85-L90) |

Sources: [src/iec60870-5/cmd/iec104client/main.go:87-196](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/main.go#L87-L196), [src/iec60870-5/internal/cliapp/engine.go:51-139](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/cliapp/engine.go#L51-L139), [src/iec60870-5/cmd/iec104client/README.md:38-92](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104client/README.md#L38-L92), [src/iec60870-5/README.md:106-107](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L106-L107)

## Server Mode Implementation

The Server mode, managed by the `iec104server` binary [src/iec60870-5/README.md:14](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L14), configures JSON-SCADA to act as an IEC 104 outstation responding to upstream master stations.

### Data Delivery via Change Stream
The server tracks real-time updates by listening to a MongoDB Change Stream on the `realtimeData` collection. When point values change, `srvapp.Engine` evaluates destination routing maps, packages the data into ASDUs, and streams changes to connected masters [src/iec60870-5/cmd/iec104server/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104server/README.md#L3-L5).

Server Data Flow
```mermaid
graph LR
    subgraph "MongoDB"
        RTD["realtimeData"]
    end

    subgraph "IEC104_Server_Process [iec104server]"
        SRVAPP_Engine["srvapp.Engine"]
        SRVAPP_Conn["srvapp.Conn"]
        CS104_Server["cs104.Server"]
        SRV_Handler["srvHandler"]
    end

    RTD -->|"Change Stream"| SRVAPP_Engine
    SRVAPP_Engine -->|"Builds ASDU & Distributes"| SRVAPP_Conn
    SRVAPP_Conn -->|"Sends ASDU via"| CS104_Server
    CS104_Server --> Master["Remote_Master"]
```
Sources: [src/iec60870-5/cmd/iec104server/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/cmd/iec104server/README.md#L3-L5)

### Command Handling
The `srvHandler` processes incoming control direction ASDUs from clients [src/iec60870-5/internal/srvapp/commands.go:104-110](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/commands.go#L104-L110). The `HandleCommandASDU` method in `srvapp.Engine` validates received commands against tag configurations and forwards valid requests to the `commandsQueue` collection [src/iec60870-5/internal/srvapp/commands.go:104-176](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/commands.go#L104-L176).

Sources: [src/iec60870-5/internal/srvapp/commands.go:104-175](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/internal/srvapp/commands.go#L104-L175), [src/iec60870-5/README.md:3-5](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L3-L5)

## Security and TLS

Encrypted communication is supported for both client and server modes through configuration properties stored in the `protocolConnections` document [src/iec60870-5/README.md:113-117](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L113-L117):
*   **`localCertFilePath`**: Path to the local certificate file (`.pfx`, `.p12`, or PEM format) [src/iec60870-5/README.md:113-117](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L113-L117).
*   **`passphrase`**: Decryption password for the local certificate container [src/iec60870-5/README.md:113-117](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L113-L117).
*   **`peerCertFilesPaths`**: List of peer certificate files for validation [src/iec60870-5/README.md:113-117](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L113-L117).
*   **`rootCertFilePath`**: Path to the trusted root CA certificate [src/iec60870-5/README.md:113-117](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L113-L117).
*   **`allowOnlySpecificCertificates`**: Enforces strict peer certificate whitelisting [src/iec60870-5/README.md:113-117](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L113-L117).
*   **`chainValidation`**: Enables or disables full certificate chain verification [src/iec60870-5/README.md:113-117](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L113-L117).

Sources: [src/iec60870-5/README.md:113-117](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L113-L117)

## IEC 60870-5-101 (Serial) and 103 Protocol Support

The driver package also provides native Go implementations for serial and auxiliary IEC protocols sharing the common infrastructure [src/iec60870-5/README.md:1-18](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L1-L18):
*   **IEC 60870-5-101 (`iec101client`, `iec101server`)**: Implements unbalanced and balanced link procedures over serial ports or TCP serial device servers (`portName`, `baudRate`, `parity`, `stopBits`) [src/iec60870-5/README.md:15-18](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L15-L18), [src/iec60870-5/README.md:118-125](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L118-L125).
*   **IEC 60870-5-103 (`iec103client`)**: Implements the protection equipment protocol using function type (`FUN`) and information number (`INF`) addressing mapped into the realtime tag store [src/iec60870-5/README.md:19-41](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L19-L41).

Sources: [src/iec60870-5/README.md:1-41](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L1-L41), [src/iec60870-5/README.md:118-125](https://github.com/riclolsen/json-scada/blob/master/src/iec60870-5/README.md#L118-L125)

---
