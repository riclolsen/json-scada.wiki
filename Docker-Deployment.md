# Docker Deployment

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/json-scada-docker-ha/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/json-scada-docker-ha/SKILL.md)
- [.dockerignore](https://github.com/riclolsen/json-scada/blob/master/.dockerignore)
- [AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md)
- [Dockerfile](https://github.com/riclolsen/json-scada/blob/master/Dockerfile)
- [Dockerfile.percona](https://github.com/riclolsen/json-scada/blob/master/Dockerfile.percona)
- [demo-docker/.env.example](https://github.com/riclolsen/json-scada/blob/master/demo-docker/.env.example)
- [demo-docker/README.md](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md)
- [demo-docker/conf/Opc.Ua.DefaultClient.Config.xml](https://github.com/riclolsen/json-scada/blob/master/demo-docker/conf/Opc.Ua.DefaultClient.Config.xml)
- [demo-docker/conf/grafana-provisioning/datasources/json-scada.yaml](https://github.com/riclolsen/json-scada/blob/master/demo-docker/conf/grafana-provisioning/datasources/json-scada.yaml)
- [demo-docker/conf/nginx-conf.d/json_scada_http.conf](https://github.com/riclolsen/json-scada/blob/master/demo-docker/conf/nginx-conf.d/json_scada_http.conf)
- [demo-docker/conf/nginx-conf.d/json_scada_https.conf](https://github.com/riclolsen/json-scada/blob/master/demo-docker/conf/nginx-conf.d/json_scada_https.conf)
- [demo-docker/docker-compose-alt.yaml](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose-alt.yaml)
- [demo-docker/docker-compose.yaml](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml)
- [demo-docker/generate-env.ps1](https://github.com/riclolsen/json-scada/blob/master/demo-docker/generate-env.ps1)
- [demo-docker/generate-env.sh](https://github.com/riclolsen/json-scada/blob/master/demo-docker/generate-env.sh)
- [demo-docker/grafana_data/grafana.db](https://github.com/riclolsen/json-scada/blob/master/demo-docker/grafana_data/grafana.db)
- [demo-docker/mongo_seed/files/demo_connections.json](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_connections.json)
- [demo-docker/mongo_seed/files/demo_connections_linux.json](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_connections_linux.json)
- [demo-docker/mongo_seed/files/demo_instances.json](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_instances.json)
- [demo-docker/mongo_seed/files/init.sh](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/init.sh)
- [docs/docker_image.md](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md)
- [platform-linux/migrate_supervisor_inis.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/migrate_supervisor_inis.sh)
- [platform-ubuntu/json-scada-install.sh](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh)
- [platform-ubuntu/mcp_server.ini](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/mcp_server.ini)
- [src/mcp-json-scada-db/.skills/demo_instances.json](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/.skills/demo_instances.json)
- [src/server_realtime_auth/app/controllers/processManagement.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/processManagement.controller.js)
- [src/server_realtime_auth/app/services/process-manager/exec.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/exec.js)
- [src/server_realtime_auth/app/services/process-manager/index.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/index.js)
- [src/server_realtime_auth/app/services/process-manager/supervisor.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/supervisor.js)
- [supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf)

</details>



JSON-SCADA supports containerized deployment through two primary mechanisms: a multi-container **Demo Docker** environment using Docker Compose for evaluation and development [demo-docker/docker-compose.yaml:1-202](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L1-L202), [demo-docker/README.md:1-24](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L1-L24), and a comprehensive `Dockerfile` for building a production-ready, all-in-one Ubuntu-based image [Dockerfile:1-9](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L1-L9). Additionally, enterprise-grade high availability can be achieved using a three-node redundant Docker Swarm architecture [docs/docker_image.md:63-74](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L63-L74). These setups orchestrate microservices, databases, and protocol drivers required for a complete SCADA/IIoT system.

Sources: [Dockerfile:1-9](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L1-L9), [demo-docker/docker-compose.yaml:1-202](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L1-L202), [demo-docker/README.md:1-24](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L1-L24), [docs/docker_image.md:63-74](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L63-L74)

---

## Docker Architecture and Process Orchestration

Inside the JSON-SCADA unified container image, `supervisord` acts as the process manager (`nodaemon=true`), ensuring that database services, web servers, and runtime daemons start in the correct sequence and restart automatically upon failure [supervisord.conf:1-6](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L1-L6). The startup execution hierarchy is governed by the `priority` configuration directive [supervisord.conf:11-65](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L11-L65).

### Process Startup Priority
| Service Name | Priority | Responsibility / File Role |
| :--- | :--- | :--- |
| `postgresql` | 10 | TimescaleDB historian storage initialization via `/usr/lib/postgresql/18/bin/postgres` [supervisord.conf:11-22](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L11-L22) |
| `mongodb` | 20 | Real-time data bus and configuration storage via `mongod` with Replica Set `rs1` enabled [supervisord.conf:26-37](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L26-L37) |
| `db_init` | 26 | One-time execution of database initialization and seeding script `/app/init_databases.sh` [supervisord.conf:41-50](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L41-L50) |
| `nginx` | 50 | Reverse proxy for the Web UI, REST endpoints, and Grafana integration via `/usr/sbin/nginx` [supervisord.conf:54-65](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L54-L65) |

Sources: [supervisord.conf:1-85](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L1-L85)

### Code Entity Mapping: Orchestration
The following diagram maps natural language deployment concepts to the specific configuration entities and scripts used within the container environment.

**Deployment Process Map**
```mermaid
graph TD
    subgraph "Container_Runtime"
        supervisord["supervisord"] -- "manages" --> PG["program:postgresql"]
        supervisord -- "manages" --> MG["program:mongodb"]
        supervisord -- "manages" --> DB["program:db_init"]
        supervisord -- "manages" --> NX["program:nginx"]
    end

    subgraph "Initialization_Logic"
        DB -- "executes" --> INIT["init_databases.sh"]
    end

    subgraph "Network_Access"
        NX -- "proxies_api" --> AUTH["server_realtime_auth"]
        NX -- "serves_hmi" --> UI["AdminUI/dist"]
    end
```
Sources: [supervisord.conf:1-65](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L1-L65), [Dockerfile:104-114](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L104-L114), [demo-docker/docker-compose.yaml:18-31](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L18-L31)

---

## Demo Docker Setup

The `demo-docker` directory provides a pre-configured multi-container environment simulating a full operational system, including automated connections to external or online IEC 60870-5-104 demo servers [demo-docker/docker-compose.yaml:1-202](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L1-L202), [demo-docker/README.md:1-17](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L1-L17).

### Exposed Ports and Network Binding
The Compose stack publishes several core ports to the host interface (controlled by `JS_BIND_ADDR`, defaulting to `127.0.0.1` for local safety) [demo-docker/docker-compose.yaml:4](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L4), [demo-docker/README.md:132-139](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L132-L139):
*   **80**: Web HMI and Admin UI served via Nginx [demo-docker/docker-compose.yaml:3](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L3)
*   **3000**: Grafana dashboard server instance (`grafana`) bound to `timescaledb` [demo-docker/docker-compose.yaml:124-166](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L124-L166)
*   **5432**: PostgreSQL/TimescaleDB historian (`timescaledb`) with trust authentication [demo-docker/docker-compose.yaml:60-82](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L60-L82)
*   **27017**: MongoDB primary replica instance (`jsdemo_mongorsn1`) running `mongod` with `rs1` replica set [demo-docker/docker-compose.yaml:37-57](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L37-L57)
*   **2404**: IEC 60870-5-104 Server instance (`iec104server`) [demo-docker/docker-compose.yaml:181-190](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L181-L190)
*   **4840**: OPC-UA Server distribution endpoint [demo-docker/README.md:13](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L13)
*   **20000**: DNP3 Server endpoint [demo-docker/README.md:14](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L14)

Sources: [demo-docker/docker-compose.yaml:1-202](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L1-L202), [demo-docker/README.md:1-141](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L1-L141)

### Code Entity Mapping: Demo Docker Compose Topology
The following diagram connects the Docker Compose services in `demo-docker/docker-compose.yaml` to their underlying databases and protocol driver runtimes.

**Demo Stack Topology**
```mermaid
graph TD
    subgraph "Docker_Compose_Services"
        MONGO["jsdemo_mongorsn1<br/>mongo:9.0"]
        DB["timescaledb<br/>timescaledb-ha:pg18"]
        GRAF["grafana<br/>grafana/grafana:latest"]
        I104S["iec104server<br/>alpine:3"]
        I104C["iec104client<br/>alpine:3"]
    end

    subgraph "Database_Collections"
        RD["realtimeData"]
        CC["protocolConnections"]
        PI["protocolDriverInstances"]
    end

    I104C -- "writes updates" --> MONGO
    I104S -- "serves points" --> MONGO
    GRAF -- "queries historian" --> DB
    MONGO -. "seeded by" -. RD
```
Sources: [demo-docker/docker-compose.yaml:1-202](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L1-L202), [demo-docker/mongo_seed/files/demo_instances.json:1-25](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_instances.json#L1-L25)

---

## Database Seeding and Initialization

When deploying via the demo compose configuration, the MongoDB instance is populated using initialization scripts and JSON seed files mounted into `/docker-entrypoint-initdb.d` [demo-docker/docker-compose.yaml:47](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L47).

### Seeding Scripts
The initialization shell script `mongo_seed/init.sh` performs the data import for protocol driver definitions, connection parameters, realtime point defaults, and user credentials [mongo_seed/init.sh:1-7](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/init.sh#L1-L7):
*   `demo_instances.json`: Seeds the `protocolDriverInstances` collection [demo-docker/mongo_seed/files/demo_instances.json:1-25](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_instances.json#L1-L25)
*   `demo_connections_linux.json`: Seeds protocol connection endpoints [demo-docker/mongo_seed/files/demo_connections_linux.json:1-13](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_connections_linux.json#L1-L13)
*   `realtimeData`: Imported via `mongoimport` from seed datasets [demo-docker/mongo_seed/files/init.sh:5](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/init.sh#L5)
*   `roles` and `users`: Imported for RBAC and access control [demo-docker/mongo_seed/files/init.sh:7-8](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/init.sh#L7-L8)
*   `iec61131-runtime`: Deploys soft-PLC logic automatically if present [demo-docker/mongo_seed/files/init.sh:15-18](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/init.sh#L15-L18)

Sources: [demo-docker/mongo_seed/files/init.sh:1-20](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/init.sh#L1-L20), [demo-docker/mongo_seed/files/demo_instances.json:1-25](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_instances.json#L1-L25)

---

## Production Image Configuration and Security Considerations

The root `Dockerfile` defines an all-in-one production container based on Ubuntu 24.04 LTS [Dockerfile:1-9](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L1-L9). It bundles the complete technology stack required for enterprise deployments without external container orchestration dependencies.

### Bundled Technology Stack
*   **Base OS**: Ubuntu 24.04 LTS (`ubuntu:24.04`) with build tools and process manager (`supervisor`) [Dockerfile:6-47](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L6-L47)
*   **Runtimes**: Node.js 24 [Dockerfile:47-52](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L47-L52), Go 1.27.1 [Dockerfile:53-60](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L53-L60)
*   **Databases**: PostgreSQL 18 with TimescaleDB extension and MongoDB 9 [demo-docker/docker-compose.yaml:38](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L38), [demo-docker/docker-compose.yaml:61](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L61)
*   **Visualization & Metrics**: Grafana [demo-docker/docker-compose.yaml:124-126](https://github.com/riclolsen/json-scada/blob/master/demo-docker/docker-compose.yaml#L124-L126), Nginx [demo-docker/conf/nginx-conf.d/json_scada_http.conf:1-15](https://github.com/riclolsen/json-scada/blob/master/demo-docker/conf/nginx-conf.d/json_scada_http.conf#L1-L15)

### Production Run Instructions and Security Best Practices
To execute the standalone production image directly via Docker or Podman:
```bash
sudo docker build --pull --no-cache -t json-scada:latest -f Dockerfile .
sudo docker run -p 80:80 -p 9000:9000 -p 4840:4840 -p 2404:2404 -p 20000:20000 -i -t json-scada:latest
```

Key security parameters to configure for production:
*   **`JS_JWT_SECRET`**: Mandatory cryptographic key used to sign web session tokens. Docker Compose will halt if this secret is undefined [demo-docker/README.md:59-60](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L59-L60). Never reuse placeholder keys or commit environment files containing production secrets [demo-docker/README.md:130-136](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L130-L136).
*   **`JS_BIND_ADDR`**: Binds exposed ports to specific network interfaces (defaulting to `127.0.0.1`) to restrict external exposure during evaluation [demo-docker/README.md:137-139](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L137-L139).

Sources: [Dockerfile:1-148](https://github.com/riclolsen/json-scada/blob/master/Dockerfile#L1-L148), [supervisord.conf:1-85](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf#L1-L85), [demo-docker/README.md:122-142](https://github.com/riclolsen/json-scada/blob/master/demo-docker/README.md#L122-L142)

---

## Three-Node Redundant Docker Swarm Deployment

For high-availability production environments, JSON-SCADA can be deployed across a cluster of three Linux hosts using Docker Swarm [docs/docker_image.md:63-74](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L63-L74). Each host runs the unified JSON-SCADA image while maintaining an independent replica of MongoDB and participating in Swarm management quorum [docs/docker_image.md:63-65](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L63-L65).

### Swarm Node Topology
| Linux Hostname | SCADA `nodeName` | Example Private IP | MongoDB Service on Overlay | Application Services |
| :--- | :--- | :--- | :--- | :--- |
| `scada1` | `node1` | `10.20.0.11` | `mongo1:27017` | `web1`, `processor1` [docs/docker_image.md:69](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L69) |
| `scada2` | `node2` | `10.20.0.12` | `mongo2:27017` | `web2`, `processor2` [docs/docker_image.md:70](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L70) |
| `scada3` | `node3` | `10.20.0.13` | `mongo3:27017` | `web3`, `processor3` [docs/docker_image.md:71](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L71) |

Sources: [docs/docker_image.md:63-74](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md#L63-L74)

---
