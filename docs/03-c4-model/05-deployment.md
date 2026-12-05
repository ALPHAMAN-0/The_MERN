# C4 Deployment: developer machine with Docker Compose

This supplementary diagram shows where the containers run when the stack is started with
`docker compose up --build` from `MERN_Boilerplate/`. It is for developers and operators. The
repository has no production hosting configuration, so production is not drawn.

```mermaid
flowchart TB
    browser["<b>Web Browser</b><br/>[Deployment node: host browser]<br/>Runs the Client Web App bundle"]
    subgraph host ["Developer machine [Deployment node: Docker Compose]"]
        subgraph clientNode ["client container [Deployment node: node:20-alpine]"]
            webI["<b>Client Web App</b><br/>[Container: Vite dev server]<br/>Published on host port 5173"]
        end
        subgraph serverNode ["server container [Deployment node: node:20-alpine]"]
            apiI["<b>API Server</b><br/>[Container: nodemon and Express]<br/>Published on host port 5050, container port 5000"]
        end
        subgraph mongoNode ["mongo container [Deployment node: mongo:7]"]
            dbI[("<b>MongoDB</b><br/>[Container: MongoDB 7]<br/>Data in the mongo_data volume")]
        end
    end

    browser -->|"Loads the app<br/>[HTTP, port 5173]"| webI
    browser -->|"Calls VITE_API_URL<br/>[HTTP, host port 5050]"| apiI
    apiI -->|"Connects with MONGO_URI<br/>[MongoDB wire protocol, port 27017]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class webI,apiI,dbI c4container
    class browser c4external
    style host fill:none,stroke:#444444
    style clientNode fill:none,stroke:#444444
    style serverNode fill:none,stroke:#444444
    style mongoNode fill:none,stroke:#444444
```

Legend: the browser is drawn grey because it is the platform, not a project container. The
three service boxes are the Compose services.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web Browser | Deployment node | Any modern browser | Runs the client bundle and sends requests |
| client container | Deployment node | `node:20-alpine` | Runs the Vite dev server with `--host` |
| server container | Deployment node | `node:20-alpine` | Runs `npm run dev` (nodemon) for the API |
| mongo container | Deployment node | `mongo:7` | Runs MongoDB with the `mongo_data` named volume |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Web Browser | Client Web App | Loads the pages | HTTP, host port 5173 |
| Web Browser | API Server | Sends auth requests to `VITE_API_URL` | HTTP, host port 5050 |
| API Server | MongoDB | Connects with `MONGO_URI` | MongoDB wire protocol, port 27017 |

Both app folders are bind-mounted into their containers, so code edits show without a rebuild.
MongoDB's port 27017 is also published on the host (see [arc42 §7](../02-arc42/07-deployment-view.md)).

**Evidence:** `MERN_Boilerplate/docker-compose.yml`, `MERN_Boilerplate/server/Dockerfile`,
`MERN_Boilerplate/client/Dockerfile`, `README.md` (Docker Setup)
