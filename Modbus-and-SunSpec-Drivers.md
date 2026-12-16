# Modbus and SunSpec Drivers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/modbus-go/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/AGENTS.md)
- [src/modbus-go/README.md](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/README.md)
- [src/modbus-go/cmd/modbusclient/README.md](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/cmd/modbusclient/README.md)
- [src/modbus-go/cmd/modbusserver/README.md](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/cmd/modbusserver/README.md)
- [src/modbus-go/go.mod](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/go.mod)
- [src/modbus-go/go.sum](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/go.sum)
- [src/modbus-go/internal/clientapp/autotag.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/autotag.go)
- [src/modbus-go/internal/clientapp/clientapp_test.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/clientapp_test.go)
- [src/modbus-go/internal/clientapp/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/connection.go)
- [src/modbus-go/internal/serverapp/watcher.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/serverapp/watcher.go)
- [src/modbus-go/internal/sunspecapp/connection.go](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/sunspecapp/connection.go)

</details>



The `modbus-go` module provides high-performance Go-based Modbus client (`MODBUS`), Modbus server (`MODBUS_SERVER`), and SunSpec client (`SUNSPEC`) protocol drivers for {json:scada}. Built on top of `go-modbus` and `go-sunspec`, these drivers replace legacy Node.js implementations while retaining exact configuration formats, command interfaces, environment variables, and protocol driver identifiers.

Sources: [src/modbus-go/AGENTS.md:1-12](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/AGENTS.md#L1-L12), [src/modbus-go/README.md:1-15](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/README.md#L1-L15)

---

## 1. Package Organization and Architecture

The `modbus-go` codebase is structured into specialized packages under `src/modbus-go/` to separate protocol encoding, networking, application logic, and security:

- `cmd/modbusclient`, `cmd/modbusserver`, `cmd/sunspecclient`: Main entry points parsing CLI arguments and environment variables.
- `internal/mbcore`: Codec logic, byte orders, Modbus register addressing, CRC/RTU framing, and JavaScript-compatible numeric semantics.
- `internal/mbnet`: Transport abstractions handling TCP, TLS, active/passive connections, serial ports, and loopback bridges.
- `internal/clientapp`: The core `MODBUS` client driver engine, connection lifecycle, polling loops, and command gating.
- `internal/serverapp`: The `MODBUS_SERVER` driver engine, point maps, and master request handlers.
- `internal/sunspecapp`: The `SUNSPEC` client driver managing unit model chain discovery and automatic point mapping.
- `internal/mbsec`: Security event generation, peer identification, and fingerprint hashing.

Sources: [src/modbus-go/AGENTS.md:38-60](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/AGENTS.md#L38-L60), [src/modbus-go/README.md:16-24](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/README.md#L16-L24)

---

## 2. Modbus Client Driver (`MODBUS`)

The Modbus client polls remote devices, maps registers to {json:scada} realtime tags, and processes outgoing commands from `commandsQueue`.

### Connection Lifecycle and Polling

The client runs via `clientapp.Connection`, which manages endpoint failover across configured `ipAddresses`, interval-based polling, and integrity cycles (`giInterval`) [src/modbus-go/internal/clientapp/connection.go:60-94](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/connection.go#L60-L94).

Read blocks are optimized via `PlanReads`, which merges adjacent tags into continuous register/coil reads separated by gaps no larger than `maxAddressGap` [src/modbus-go/internal/clientapp/connection.go:155-157](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/connection.go#L155-L157), [src/modbus-go/internal/clientapp/clientapp_test.go:46-68](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/clientapp_test.go#L46-L68).

```mermaid
graph TD
    subgraph "clientapp"
        A["NewConnection"] --> B["Connection.Start"]
        B --> C["PlanReads"]
        C --> D["PollLoop"]
        D --> E["sourceDataUpdate"]
    end

```

Sources: [src/modbus-go/cmd/modbusclient/README.md:37-83](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/cmd/modbusclient/README.md#L37-L83), [src/modbus-go/internal/clientapp/connection.go:60-170](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/connection.go#L60-L170), [src/modbus-go/internal/clientapp/clientapp_test.go:46-68](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/clientapp_test.go#L46-L68)

---

## 3. Modbus Server Driver (`MODBUS_SERVER`)

The Modbus server exposes {json:scada} realtime tags to third-party Modbus masters over TCP, TLS, Serial, or RTU-over-TCP/TLS. Writes received from external masters are translated and pushed into the command pipeline.

### Watcher Loop and Point Maps

The server maintains a synchronized point map via `serverapp.Watcher`, which performs an initial full load from MongoDB collections followed by a live change stream listener on `realtimeData` [src/modbus-go/internal/serverapp/watcher.go:31-98](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/serverapp/watcher.go#L31-L98).

```mermaid
graph TD
    subgraph "serverapp"
        W["Watcher.Run"] --> FR["FullReload"]
        FR --> PM["PointMap.Rebuild"]
        W --> CS["Coll.Watch Pipeline"]
        CS -->|"ExtractTagDoc"| PM
    end

```

Sources: [src/modbus-go/cmd/modbusserver/README.md:41-83](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/cmd/modbusserver/README.md#L41-L83), [src/modbus-go/internal/serverapp/watcher.go:31-157](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/serverapp/watcher.go#L31-L157)

---

## 4. SunSpec Client Driver (`SUNSPEC`)

The SunSpec driver discovers and polls SunSpec-compliant devices (such as solar inverters and meters) over Modbus links using `go-sunspec`.

### Discovery and Auto-Tagging

Upon connection, the driver queries each configured `unitIds` to discover the complete model chain. When `autoCreateTags` is enabled, it automatically generates point configuration documents in MongoDB based on discovered models and points (`<model>[#n]/[<group>[i]/...]<point>`) [src/modbus-go/AGENTS.md:51-55](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/AGENTS.md#L51-L55).

Values are published directly as whole `sourceDataUpdate` documents to allow data processors to consume them efficiently in correct sequence (`readSeq`) [src/modbus-go/AGENTS.md:51-55](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/AGENTS.md#L51-L55), [src/modbus-go/internal/sunspecapp/connection.go:124-126](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/sunspecapp/connection.go#L124-L126).

Sources: [src/modbus-go/AGENTS.md:51-56](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/AGENTS.md#L51-L56), [src/modbus-go/internal/sunspecapp/connection.go:80-130](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/sunspecapp/connection.go#L80-L130), [src/modbus-go/README.md:20-24](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/README.md#L20-L24)

---

## 5. Register Mapping, Value Encoding, and Auto-Tag Creation

### Object Addressing and ASDUs

Tags reference Modbus data areas via `protocolSourceObjectAddress` (client) or `protocolDestinationObjectAddress` (server) using the syntax `<area>:<offset>[.b<bit>]`:
- `co`: Coils (FC1, FC5, FC15)
- `di`: Discrete Inputs (FC2)
- `hr`: Holding Registers (FC3, FC6, FC16, FC22)
- `ir`: Input Registers (FC4)

Classic 1-based Modicon addresses (e.g., `40001`) are supported when `useModiconAddresses: true` is configured [src/modbus-go/README.md:83-100](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/README.md#L83-L100).

### Byte Orders

Wire registers are 16-bit big-endian words. Byte ordering can be explicitly appended to the ASDU type (e.g., `float32_cdab`, `int32_le`, `uint64_ghefcdab`) or inherit connection-level defaults (`byteOrder16`, `byteOrder32`, `byteOrder64`, `byteOrderStr`) [src/modbus-go/README.md:62-82](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/README.md#L62-L82).

### Auto-Tag Creation

The `clientapp.AutoCreateTags` function parses operator topic definitions (`"TAG_NAME|<area>:<offset>:<type[_byteorder]>[count]"`) and provisions missing database entries complete with initial data types, scaling factors (`kconv1: 1.0`, `kconv2: 0.0`), and boolean text definitions [src/modbus-go/internal/clientapp/autotag.go:36-77,118-212](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/autotag.go#L36-L77).

Sources: [src/modbus-go/README.md:44-100](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/README.md#L44-L100), [src/modbus-go/internal/clientapp/autotag.go:36-212](https://github.com/riclolsen/json-scada/blob/master/src/modbus-go/internal/clientapp/autotag.go#L36-L212)

---
