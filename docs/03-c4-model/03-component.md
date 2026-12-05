# C4 Level 3: Component, API Server and Client Web App

This level opens the two containers that have real internal structure. It is for developers.
MongoDB has one model and one connector, both shown inside the API Server, so it has no diagram
of its own.

## API Server

```mermaid
flowchart TB
    client["<b>Client Web App</b><br/>[Container: React]"]
    db[("<b>MongoDB</b><br/>[Container: MongoDB 7]")]
    subgraph apiBoundary ["API Server [Container: Express 5]"]
        app["<b>App Setup</b><br/>[Component: Express app]<br/>Loads env, CORS, JSON and cookie parsing, mounts /api/auth"]
        dbconn["<b>Database Connector</b><br/>[Component: Mongoose connect]<br/>Connects with MONGO_URI at start-up"]
        routes["<b>Auth Routes</b><br/>[Component: Express Router]<br/>Maps the four auth URLs"]
        ctrl["<b>Auth Controller</b><br/>[Component: Express handlers]<br/>Register, login, logout and current user"]
        mw["<b>Protect Middleware</b><br/>[Component: Express middleware]<br/>Verifies the token cookie and loads req.user"]
        token["<b>Token Utility</b><br/>[Component: jsonwebtoken]<br/>Signs the JWT and sets the token cookie"]
        model["<b>User Model</b><br/>[Component: Mongoose model]<br/>User schema, password hash, password check"]
    end

    client -->|"Calls /api/auth using cookies<br/>[JSON over HTTP]"| app
    app -->|"Mounts routes at /api/auth"| routes
    app -->|"Connects at start-up"| dbconn
    dbconn -->|"Opens connection<br/>[MongoDB wire protocol]"| db
    routes -->|"POST register, login and logout"| ctrl
    routes -->|"GET me, through"| mw
    mw -->|"Calls next() to"| ctrl
    ctrl -->|"Finds and creates users through"| model
    ctrl -->|"Signs the token with"| token
    mw -->|"Loads the user through"| model
    model -->|"Reads and writes<br/>[MongoDB wire protocol]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class client,db c4container
    class app,dbconn,routes,ctrl,mw,token,model c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| App Setup | Component | Express app | Loads env, sets CORS, JSON and cookie parsing, mounts the auth routes, starts listening | `MERN_Boilerplate/server/index.js` |
| Database Connector | Component | Mongoose connect | Connects with `MONGO_URI`; exits the process if the connection fails | `MERN_Boilerplate/server/config/db.js` |
| Auth Routes | Component | Express Router | Maps `/register`, `/login`, `/logout` and `/me` | `MERN_Boilerplate/server/routes/auth.routes.js` |
| Auth Controller | Component | Express handlers | Register, login, logout and current-user logic | `MERN_Boilerplate/server/controllers/auth.controller.js` |
| Protect Middleware | Component | Express middleware | Reads the `token` cookie, verifies the JWT, loads the user without the password | `MERN_Boilerplate/server/middleware/auth.middleware.js` |
| Token Utility | Component | jsonwebtoken | Signs the JWT with `JWT_SECRET` and sets the cookie | `MERN_Boilerplate/server/utils/generateToken.js` |
| User Model | Component | Mongoose model | User schema, bcrypt hash on save, password comparison | `MERN_Boilerplate/server/models/user.model.js` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Client Web App | App Setup | Sends auth requests with cookies | JSON over HTTP |
| App Setup | Auth Routes | Mounts the router at `/api/auth` | Express |
| App Setup | Database Connector | Connects at start-up (not awaited; see arc42 §11) | Function call |
| Database Connector | MongoDB | Opens the connection | MongoDB wire protocol |
| Auth Routes | Auth Controller | Register, login and logout | Function call |
| Auth Routes | Protect Middleware | Guards `GET /me` | Function call |
| Protect Middleware | Auth Controller | Passes to the current-user handler with `next()` | Function call |
| Auth Controller | User Model | Finds and creates users | Mongoose |
| Auth Controller | Token Utility | Signs the token and sets the cookie | Function call |
| Protect Middleware | User Model | Loads the user by the token's `id` | Mongoose |
| User Model | MongoDB | Reads and writes user documents | MongoDB wire protocol |

## Client Web App

```mermaid
flowchart TB
    server["<b>API Server</b><br/>[Container: Express 5]"]
    entry["<b>Entry Point</b><br/>[Component: React DOM]<br/>Renders the root component into the page"]
    subgraph clientBoundary ["Client Web App [Container: React]"]
        root["<b>Root Component</b><br/>[Component: React]<br/>Vite starter page, not yet wired to auth"]
        authctx["<b>Auth Context</b><br/>[Component: React context]<br/>Holds user, loading, login and logout"]
        guard["<b>Route Guard</b><br/>[Component: React Router Navigate]<br/>Shows Loading, or redirects when there is no user"]
        apiclient["<b>API Client</b><br/>[Component: Axios]<br/>Base URL from VITE_API_URL, sends cookies"]
    end

    entry -->|"Renders"| root
    root -.->|"Not mounted yet"| authctx
    root -.->|"Not mounted yet"| guard
    guard -->|"Reads the user from"| authctx
    authctx -->|"Calls get and post on /auth"| apiclient
    apiclient -->|"Sends HTTP requests with cookies<br/>[JSON over HTTP]"| server

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class server c4container
    class entry,root,authctx,guard,apiclient c4component
    style clientBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry Point | Component | React DOM | Mounts the React tree in strict mode | `MERN_Boilerplate/client/src/main.jsx` |
| Root Component | Component | React | Currently the Vite starter page; does not use the auth context or the guard | `MERN_Boilerplate/client/src/App.jsx` |
| Auth Context | Component | React context | Holds `user`, `loading`, `login` and `logout`; calls `/auth/me` on mount | `MERN_Boilerplate/client/src/context/AuthContext.jsx` |
| Route Guard | Component | React Router `Navigate` | Shows "Loading..." or redirects to `/login` when there is no user | `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx` |
| API Client | Component | Axios | One Axios instance with `VITE_API_URL` and `withCredentials: true` | `MERN_Boilerplate/client/src/api/axios.js` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry Point | Root Component | Renders the app | React |
| Root Component | Auth Context | Would provide the context (not mounted yet) | React context |
| Root Component | Route Guard | Would guard the pages (not mounted yet) | React |
| Route Guard | Auth Context | Reads the current user | `useAuth()` |
| Auth Context | API Client | Calls `/auth/me`, `/auth/login` and `/auth/logout` | Axios |
| API Client | API Server | Sends requests with the cookie | JSON over HTTP |

**Evidence:** `MERN_Boilerplate/server/routes/auth.routes.js`, `MERN_Boilerplate/server/middleware/auth.middleware.js`,
`MERN_Boilerplate/client/src/main.jsx`, `MERN_Boilerplate/client/src/App.jsx`,
`MERN_Boilerplate/client/src/context/AuthContext.jsx`, `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx`,
`MERN_Boilerplate/client/src/api/axios.js`
