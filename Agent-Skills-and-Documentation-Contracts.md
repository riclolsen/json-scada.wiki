# Agent Skills and Documentation Contracts

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/skills/json-scada-docker-ha/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/json-scada-docker-ha/SKILL.md)
- [.agents/skills/protocol-driver-development/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md)
- [.dockerignore](https://github.com/riclolsen/json-scada/blob/master/.dockerignore)
- [AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md)
- [Dockerfile](https://github.com/riclolsen/json-scada/blob/master/Dockerfile)
- [Dockerfile.percona](https://github.com/riclolsen/json-scada/blob/master/Dockerfile.percona)
- [docs/docker_image.md](https://github.com/riclolsen/json-scada/blob/master/docs/docker_image.md)
- [platform-linux/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-linux/AGENTS.md)
- [platform-linux/install-lib.sh](https://github.com/riclolsen/json-scada/blob/master/platform-linux/install-lib.sh)
- [platform-rhel/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/AGENTS.md)
- [platform-rhel/inkscape-plus-sage.sh](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/inkscape-plus-sage.sh)
- [platform-rhel/json-scada-install.sh](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/json-scada-install.sh)
- [platform-rhel/nodered_runtime.ini](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/nodered_runtime.ini)
- [platform-rhel/server_realtime_auth.ini](https://github.com/riclolsen/json-scada/blob/master/platform-rhel/server_realtime_auth.ini)
- [platform-ubuntu/json-scada-install.sh](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/json-scada-install.sh)
- [platform-ubuntu/mcp_server.ini](https://github.com/riclolsen/json-scada/blob/master/platform-ubuntu/mcp_server.ini)
- [src/mcp-json-scada-db/AGENTS.md](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md)
- [src/mcp-json-scada-db/README.md](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md)
- [src/mcp-json-scada-db/package-lock.json](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/package-lock.json)
- [src/mcp-json-scada-db/package.json](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/package.json)
- [src/mcp-json-scada-db/src/jsonscada/drivers.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/jsonscada/drivers.ts)
- [src/mcp-json-scada-db/src/mcp-server.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts)
- [src/mcp-json-scada-db/src/skill-catalog.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/skill-catalog.ts)
- [src/mcp-json-scada-db/src/tools/displays.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/displays.ts)
- [src/mcp-json-scada-db/src/tools/history.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/history.ts)
- [src/mcp-json-scada-db/src/tools/inspect.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/inspect.ts)
- [src/mcp-json-scada-db/src/tools/skills.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/skills.ts)
- [src/mcp-json-scada-db/src/tools/status.ts](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/tools/status.ts)
- [src/server_realtime_auth/app/controllers/processManagement.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/processManagement.controller.js)
- [src/server_realtime_auth/app/services/process-manager/exec.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/exec.js)
- [src/server_realtime_auth/app/services/process-manager/index.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/index.js)
- [src/server_realtime_auth/app/services/process-manager/supervisor.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/services/process-manager/supervisor.js)
- [supervisord.conf](https://github.com/riclolsen/json-scada/blob/master/supervisord.conf)

</details>



## Purpose and Scope

This page documents the AI agent infrastructure used in the JSON-SCADA repository. It covers the DOX framework governed by `AGENTS.md` work contracts [AGENTS.md:1-37](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md#L1-L37), the organization of specialized capabilities within the `.agents`, `.claude`, and `.opencode` skill trees, and the runtime wiring provided by the Model Context Protocol (MCP) server (`mcp-json-scada-db`) to expose these skills dynamically to AI clients [src/mcp-json-scada-db/README.md:37-49](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L37-L49).

Sources: [AGENTS.md:1-37](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md#L1-L37), [src/mcp-json-scada-db/README.md:37-49](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L37-L49)

---

## 1. The DOX Framework and AGENTS.md Contracts

The repository relies on the DOX framework, a hierarchical set of `AGENTS.md` files acting as binding work contracts for specific subtrees and modules [AGENTS.md:1-10](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md#L1-L10).

### Core Contract Mechanics
- **Inheritance & Hierarchy:** The root `AGENTS.md` file defines project-wide instructions and global workflow rules [AGENTS.md:37-43](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md#L37-L43). Domain-specific directories contain child `AGENTS.md` files (such as `src/AGENTS.md` and `src/mcp-json-scada-db/AGENTS.md`) that inherit parent constraints while detailing local schemas, runtimes, and boundaries [AGENTS.md:40-43](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md#L40-L43).
- **Session Walk Protocol:** AI agents are required to read the root contract, identify targeted file paths, traverse the directory tree, and ingest every applicable `AGENTS.md` file along the route prior to performing edits [AGENTS.md:11-22](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md#L11-L22).
- **Post-Edit Passes:** Every change requires a DOX pass to ensure that purpose, local contracts, verification steps, and child indices remain accurate [AGENTS.md:23-36](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md#L23-L36).

```mermaid
graph TD
    RootDoc["Root AGENTS.md"] --> SrcDoc["src/AGENTS.md"]
    SrcDoc --> McpDoc["src/mcp-json-scada-db/AGENTS.md"]
    SrcDoc --> CalcDoc["src/calculations/AGENTS.md"]
    RootDoc --> PlatformDoc["platform-linux/AGENTS.md"]

    subgraph "DOX Resolution Chain"
    RootDoc
    SrcDoc
    McpDoc
    end

    classDef default fill:none,stroke:#333,stroke-width:2px;
```
*Figure 1: DOX documentation inheritance hierarchy traversing from the root contract down to module-specific subtrees.*

Sources: [AGENTS.md:1-43](https://github.com/riclolsen/json-scada/blob/master/AGENTS.md#L1-L43), [src/mcp-json-scada-db/AGENTS.md:1-10](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L1-L10)

---

## 2. Skill Trees Structure (`.agents`, `.claude`, `.opencode`)

Specialized AI assistant instructions and executable capability definitions are housed inside structured skill trees located in root-level and module-level hidden folders (such as `.agents/skills/` and parallel `.claude/` / `.opencode/` configurations).

### Skill Anatomy
Each skill is contained within its own directory and centers around a `SKILL.md` file [src/mcp-json-scada-db/README.md:37-49](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L37-L49). A skill comprises:
1. **YAML Frontmatter:** Defines the skill name and operational description used by discovery registries [.agents/skills/protocol-driver-development/SKILL.md:1-4](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L1-L4).
2. **Markdown Body:** Contains technical guidance, architectural constraints, reference code snippets, and integration guidelines [.agents/skills/protocol-driver-development/SKILL.md:6-54](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L6-L54).
3. **Asset Manifests:** Accompanying reference documents or template files included within the skill package.

| Skill Tree Path | Target Platform / Assistant | Core Purpose |
|-----------------|-----------------------------|--------------|
| [.agents/skills/protocol-driver-development/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md) | General AI / MCP Extension | Guide protocol driver implementation, database bindings, and client/server patterns [.agents/skills/protocol-driver-development/SKILL.md:1-4](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L1-L4) |
| [.agents/skills/svg-scada/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/svg-scada/SKILL.md) | SVG Display Authoring | Describe SCADA markup and symbol bindings for HMI synoptic screens [src/mcp-json-scada-db/README.md:41-45](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L41-L45) |
| [.agents/skills/graphql-api-apps/SKILL.md](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/graphql-api-apps/SKILL.md) | API Integration | Detail GraphQL interactions and custom client application wiring [src/mcp-json-scada-db/README.md:41-45](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L41-L45) |

Sources: [src/mcp-json-scada-db/README.md:37-49](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L37-L49), [.agents/skills/protocol-driver-development/SKILL.md:1-54](https://github.com/riclolsen/json-scada/blob/master/.agents/skills/protocol-driver-development/SKILL.md#L1-L54)

---

## 3. Skill Catalog Wiring and MCP Integration

The MCP server (`mcp-json-scada-db`) bridges static filesystem skill definitions and live AI clients by implementing the Model Context Protocol Skills extension (`io.modelcontextprotocol/skills`) [src/mcp-json-scada-db/README.md:37-49](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L37-L49).

### Runtime Data Flow and Initialization
When the MCP server starts via `src/mcp-server.ts`, it initializes a `ConnectionManager` [src/mcp-json-scada-db/src/mcp-server.ts:74](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts#L74), reads service configuration parameters [src/mcp-json-scada-db/src/mcp-server.ts:66](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts#L66), and invokes `loadSkillCatalog()` [src/mcp-json-scada-db/src/mcp-server.ts:49](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts#L49) to parse available skill files.

```mermaid
graph TD
    Startup[NodeJS Entrypoint src/mcp-server.ts] --> LoadCatalog[loadSkillCatalog src/skill-catalog.ts]
    LoadCatalog --> ScanFiles[Scan .agents/skills/ & Driver Registry]
    ScanFiles --> AttachCatalog[skills.attach McpServer instance]
    AttachCatalog --> RegisterTools[registerSkillTools /tools/skills.ts]

    subgraph "MCP Client Interaction"
    ClientReq[Client Request server/discover] --> SkillDiscovery[Return io.modelcontextprotocol/skills]
    SkillDiscovery --> ListCmd[skills/list Catalog]
    ListCmd --> ReadRes[resources/read SKILL.md Manifest]
    end

    classDef default fill:none,stroke:#333,stroke-width:2px;
```
*Figure 2: Initialization sequence and request routing for MCP-enabled skills.*

### Key Functions and Modules
- **`loadSkillCatalog()` (`src/skill-catalog.ts`):** Scans the installation directory's `.agents/skills` subtree, parses YAML frontmatter and manifests, computes SHA-256 digests and byte sizes for published files, and builds the skill registry [src/mcp-json-scada-db/AGENTS.md:34-36](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L34-L36).
- **`registerSkillTools()` (`src/tools/skills.ts`):** Exposes runtime tools such as `get_svg_scada_skill` [src/mcp-json-scada-db/AGENTS.md:33-34](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L33-L34) and resource handlers (`json-scada://skills/...`) allowing clients to fetch skill markdown contents dynamically [src/mcp-json-scada-db/AGENTS.md:33-34](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L33-L34).
- **Driver Configuration Skills (`src/driver-configuration-skills.ts`):** Programmatically generates configuration skills for every protocol driver registered in `PROTOCOL_DRIVERS`, deriving URIs (e.g., `skill://configure-modbus-server/SKILL.md`) and attaching driver-specific README files as reference assets [src/mcp-json-scada-db/AGENTS.md:35-37](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L35-L37).

Sources: [src/mcp-json-scada-db/README.md:37-49](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/README.md#L37-L49), [src/mcp-json-scada-db/AGENTS.md:31-37](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/AGENTS.md#L31-L37), [src/mcp-json-scada-db/src/mcp-server.ts:48-50](https://github.com/riclolsen/json-scada/blob/master/src/mcp-json-scada-db/src/mcp-server.ts#L48-L50)

---
