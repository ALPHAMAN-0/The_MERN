# C4 Level 2: Container, MERN Boilerplate

This diagram zooms into the system. It shows the three runnable parts and how they talk. It is
for technical people. The client runs inside the user's browser, and it is served by the Vite
dev server during development.

```mermaid
flowchart TB
    user(["<b>End User</b><br/>[Person]"])
    subgraph boundary ["MERN Boilerplate [Software System]"]
        client["<b>Client Web App</b><br/>[Container: React 19, Vite 8]<br/>Login and register pages, auth context, API calls"]
        api["<b>API Server</b><br/>[Container: Express 5 on Node.js 20]<br/>Register, login, logout and current-user endpoints"]
        db[("<b>MongoDB</b><br/>[Container: MongoDB 7 with Mongoose 9]<br/>Stores user accounts")]
    end

    user -->|"Uses in a browser<br/>[HTTP]"| client
    client -->|"Calls /api/auth with cookies<br/>[JSON over HTTP, CORS with credentials]"| api
    api -->|"Reads and writes users<br/>[MongoDB wire protocol via Mongoose]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class user c4person
    class client,api,db c4container
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Client Web App | Container | React 19, Vite 8, Axios | Shows the pages and keeps the current user in a context |
| API Server | Container | Express 5, Node.js 20, jsonwebtoken, bcryptjs | Checks credentials, issues the session cookie, serves the auth API |
| MongoDB | Container (data store) | MongoDB 7, Mongoose 9 | Stores user accounts in the `mongo_data` volume when run with Compose |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End User | Client Web App | Uses the pages | HTTP |
| Client Web App | API Server | Calls the auth endpoints; the browser sends the `token` cookie | JSON over HTTP, `withCredentials` |
| API Server | MongoDB | Reads and writes user documents | MongoDB wire protocol (Mongoose) |

The API Server accepts requests only from the origin in `CLIENT_URL` (CORS). The client's base
URL is `VITE_API_URL`. Both names are environment variables; no values are stored in the docs.

**Evidence:** `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js`,
`MERN_Boilerplate/docker-compose.yml`, `MERN_Boilerplate/server/config/db.js`
