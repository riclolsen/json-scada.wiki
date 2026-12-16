# Security Model

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [demo-docker/mongo_seed/files/demo_roles.json](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_roles.json)
- [demo-docker/mongo_seed/files/demo_users.json](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_users.json)
- [mongo_seed/roles.json](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/roles.json)
- [mongo_seed/users.json](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/users.json)
- [src/certificate-creator/client.conf](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/client.conf)
- [src/certificate-creator/create_certs.sh](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/create_certs.sh)
- [src/certificate-creator/server.conf](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/server.conf)
- [src/server_realtime_auth/app/config/auth.config.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js)
- [src/server_realtime_auth/app/controllers/user.controller.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/user.controller.js)
- [src/server_realtime_auth/app/middlewares/index.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/middlewares/index.js)
- [src/server_realtime_auth/app/models/double.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/double.js)
- [src/server_realtime_auth/app/models/protocolDriverInstance.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/protocolDriverInstance.model.js)
- [src/server_realtime_auth/app/models/role.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/role.model.js)
- [src/server_realtime_auth/app/models/user.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/user.model.js)
- [src/server_realtime_auth/app/models/userAction.model.js](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/userAction.model.js)

</details>



The security model of JSON-SCADA provides a multi-layered defense architecture protecting web access, API interactions, and industrial protocol communication. It combines Role-Based Access Control (RBAC), JSON Web Tokens (JWT) with user token versioning (`tokenVersion`), LDAP/Active Directory integration configurations, and Transport Layer Security (TLS) certificate provisioning tools.

Sources: [src/server_realtime_auth/app/config/auth.config.js:1-75](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L1-L75), [src/server_realtime_auth/app/models/user.model.js:1-24](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/user.model.js#L1-L24)

---

## Authentication Mechanisms

The authentication subsystem handles identity verification via local database credentials or external LDAP/AD directories, enforcing secure token tracking through user models and configuration settings.

### JWT and User Model Versioning
Authentication for the Web HMI and Admin UI relies on JSON Web Tokens.
- **Configuration**: The JWT secret key is defined in `auth.config.js` (`secret: 'json-scada-secret-key'`) [src/server_realtime_auth/app/config/auth.config.js:3-5](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L3-L5).
- **Token Versioning**: The `User` model includes a `tokenVersion` field (default `0`), which is incremented on password changes so that tokens carrying an older version are refused [src/server_realtime_auth/app/models/user.model.js:18-20](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/user.model.js#L18-L20). LDAP user synchronization fields (`isLDAPUser`, `ldapDN`, `lastLDAPSync`) are also tracked per user document [src/server_realtime_auth/app/models/user.model.js:15-18](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/user.model.js#L15-L18).

Sources: [src/server_realtime_auth/app/config/auth.config.js:1-6](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L1-L6), [src/server_realtime_auth/app/models/user.model.js:1-24](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/user.model.js#L1-L24)

### LDAP/AD Integration
JSON-SCADA supports directory authentication against LDAP or Active Directory servers when enabled via configuration [src/server_realtime_auth/app/config/auth.config.js:8-10](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L8-L10).
- **Configuration Parameters**: Defined in `auth.config.js`, including `url`, `bindDN`, `bindCredentials`, `searchBase`, `searchFilter` (`(uid={{username}})`), and attribute mappings for username, email, and display name [src/server_realtime_auth/app/config/auth.config.js:31-44](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L31-L44).
- **Group Mapping**: Maps external directory groups to internal roles using the `groupMapping` dictionary (e.g., mapping mathematician or scientist groups to local roles) [src/server_realtime_auth/app/config/auth.config.js:47-51](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L47-L51).
- **Transport Security**: LDAP connections support detailed `tlsOptions` such as `rejectUnauthorized`, `minVersion` ('TLSv1.2'), and `maxVersion` ('TLSv1.3') [src/server_realtime_auth/app/config/auth.config.js:59-73](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L59-L73).

Sources: [src/server_realtime_auth/app/config/auth.config.js:1-75](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L1-L75)

### Authentication and Token Verification Flow
Title: "Authentication and Token Verification Flow"
```mermaid
sequenceDiagram
    participant UserBrowser as "UserBrowser"
    participant AuthController as "user.controller.js"
    participant UserModel as "User(mongoose.model)"
    participant AuthConfig as "auth.config.js"

    UserBrowser->>AuthController: "POST /login (Credentials)"
    AuthController->>UserModel: "Query user & verify password"
    UserModel-->>AuthController: "User Document (roles, tokenVersion)"
    AuthController-->>UserBrowser: "JWT Token & httpOnly Cookie"
    UserBrowser->>AuthController: "Request with x-access-token"
    AuthController->>AuthConfig: "Validate secret & config"
    AuthConfig-->>AuthController: "Config OK"
    AuthController-->>UserBrowser: "Authenticated Response / Board"
```
Sources: [src/server_realtime_auth/app/controllers/user.controller.js:1-21](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/user.controller.js#L1-L21), [src/server_realtime_auth/app/models/user.model.js:1-24](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/user.model.js#L1-L24), [src/server_realtime_auth/app/config/auth.config.js:1-75](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L1-L75)

---

## Role-Based Access Control (RBAC)

Permissions are assigned through roles stored in MongoDB collections (`mongo_seed/roles.json`, `demo-docker/mongo_seed/files/demo_roles.json`).

### Core Roles and Capabilities
Roles define granular administrative and operational rights. For example, the `admin` role enables `isAdmin`, `sendCommands`, `ackAlarms`, `cimEngineering`, and `editDisplays` [mongo_seed/roles.json:6-22](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/roles.json#L6-L22). The `user` role permits operational tasks like sending commands and acknowledging alarms without administrative privileges [mongo_seed/roles.json:31-47](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/roles.json#L31-L47). The `security` role restricts command execution while enabling security event viewing (`viewSecEvents`) [mongo_seed/roles.json:52-68](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/roles.json#L52-L68).

Sources: [mongo_seed/roles.json:1-69](https://github.com/riclolsen/json-scada/blob/master/mongo_seed/roles.json#L1-L69), [demo-docker/mongo_seed/files/demo_roles.json:1-69](https://github.com/riclolsen/json-scada/blob/master/demo-docker/mongo_seed/files/demo_roles.json#L1-L69)

---

## Protocol-Level Security (TLS)

Industrial protocol connections and secure communications utilize X.509 certificates generated through automated scripting.

### Certificate Generation Scripting
Certificate creation for development and production is facilitated by `create_certs.sh`, which generates Certificate Authority (CA), server, and client keys/certificates (`.key`, `.crt`, `.pfx`) using OpenSSL with configurable RSA bit lengths [src/certificate-creator/create_certs.sh:1-65](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/create_certs.sh#L1-L65). Client and server configurations (`client.conf`, `server.conf`) define subject alternate names and key usages for secure handshakes [src/certificate-creator/client.conf:1-15](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/client.conf#L1-L15), [src/certificate-creator/server.conf:1-15](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/server.conf#L1-L15).

Sources: [src/certificate-creator/create_certs.sh:1-65](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/create_certs.sh#L1-L65), [src/certificate-creator/client.conf:1-15](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/client.conf#L1-L15), [src/certificate-creator/server.conf:1-15](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/server.conf#L1-L15)

### Security Model Code Entity Mapping
Title: "Security Model Code Entity Mapping"
```mermaid
classDiagram
    class authConfig {
        +secret String
        +ldap Object
    }
    class UserModel {
        +username String
        +email String
        +password String
        +roles ObjectId[]
        +isLDAPUser Boolean
        +tokenVersion Number
    }
    class UserController {
        +login(req, res)
        +userBoard(req, res)
        +adminBoard(req, res)
    }
    class CreateCertsScript {
        +ROOTPATH String
        +FQDN String
        +PASSWORD String
    }

    UserController --> UserModel : "queries & authenticates"
    UserController --> authConfig : "uses settings"
    CreateCertsScript --> authConfig : "provisions TLS options"
```
Sources: [src/server_realtime_auth/app/config/auth.config.js:1-75](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/config/auth.config.js#L1-L75), [src/server_realtime_auth/app/models/user.model.js:1-24](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/models/user.model.js#L1-L24), [src/server_realtime_auth/app/controllers/user.controller.js:1-21](https://github.com/riclolsen/json-scada/blob/master/src/server_realtime_auth/app/controllers/user.controller.js#L1-L21), [src/certificate-creator/create_certs.sh:1-65](https://github.com/riclolsen/json-scada/blob/master/src/certificate-creator/create_certs.sh#L1-L65)

---
