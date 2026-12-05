# 5. Building block view

This section shows the parts of the system and what each one is responsible for. The diagrams
are in [C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

## Level 1: Whole system

The system has three containers: the Client Web App, the API Server and MongoDB. See
[C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Client Web App | Pages, auth state, API calls | `MERN_Boilerplate/client` |
| API Server | Auth endpoints, JWT checks, user storage | `MERN_Boilerplate/server` |
| MongoDB | Persistent user data (Compose service or local install) | `MERN_Boilerplate/docker-compose.yml` |

## Level 2: API Server

See [C4 Level 3: API Server](../03-c4-model/03-component.md#api-server).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| App Setup | Loads env, sets CORS, JSON and cookie parsing, mounts the auth routes, starts listening | `MERN_Boilerplate/server/index.js` |
| Database Connector | Connects with `MONGO_URI`; exits the process on failure | `MERN_Boilerplate/server/config/db.js` |
| Auth Routes | Maps the four auth URLs to controllers and middleware | `MERN_Boilerplate/server/routes/auth.routes.js` |
| Auth Controller | Register, login, logout and current-user logic | `MERN_Boilerplate/server/controllers/auth.controller.js` |
| Protect Middleware | Reads the `token` cookie, verifies the JWT, loads the user | `MERN_Boilerplate/server/middleware/auth.middleware.js` |
| User Model | User schema, password hash on save, password check | `MERN_Boilerplate/server/models/user.model.js` |
| Token Utility | Signs the JWT and sets the cookie | `MERN_Boilerplate/server/utils/generateToken.js` |

## Level 2: Client Web App

See [C4 Level 3: Client Web App](../03-c4-model/03-component.md#client-web-app).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry Point | Mounts the React tree in strict mode | `MERN_Boilerplate/client/src/main.jsx` |
| Root Component | Currently the Vite starter page; does not use the auth context or the guard | `MERN_Boilerplate/client/src/App.jsx` |
| Auth Context | Holds `user`, `loading`, `login` and `logout`; calls `/auth/me` on mount | `MERN_Boilerplate/client/src/context/AuthContext.jsx` |
| API Client | Axios instance with `VITE_API_URL` and `withCredentials` | `MERN_Boilerplate/client/src/api/axios.js` |
| Route Guard | Shows "Loading..." or redirects to `/login` when there is no user | `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx` |

`AuthProvider` and `ProtectedRoute` exist but are not used: `MERN_Boilerplate/client/src/main.jsx`
and `MERN_Boilerplate/client/src/App.jsx` do not mount them. The dashed lines in C4 Level 3 show
these parts.

**Evidence:** `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/server/routes/auth.routes.js`,
`MERN_Boilerplate/client/src/main.jsx`, `MERN_Boilerplate/client/src/App.jsx`,
`MERN_Boilerplate/client/src/context/AuthContext.jsx`
