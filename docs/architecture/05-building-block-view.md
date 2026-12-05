# 5. Building block view

## Level 1: Whole system

```mermaid
flowchart TD
  Client["Client app MERN_Boilerplate client"] -->|"HTTP JSON with cookies"| Server["Server API MERN_Boilerplate server"]
  Server -->|"Mongoose"| Mongo["MongoDB container"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Client app | Pages, auth state, API calls | `MERN_Boilerplate/client` |
| Server API | Auth endpoints, JWT checks, user storage | `MERN_Boilerplate/server` |
| MongoDB | Persistent user data (provided by Docker Compose or a local install) | `MERN_Boilerplate/docker-compose.yml` |

## Level 2: Server

```mermaid
flowchart TD
  Index["index.js app setup"] -->|"connectDB"| DB["config db.js"]
  Index -->|"app.use api auth"| Routes["routes auth.routes.js"]
  Routes -->|"GET me"| MW["middleware auth.middleware.js"]
  Routes -->|"register login logout"| Ctrl["controllers auth.controller.js"]
  MW -->|"findById"| Model["models user.model.js"]
  Ctrl -->|"findOne create"| Model
  Ctrl -->|"sign and set cookie"| Token["utils generateToken.js"]
  DB -->|"connect"| Mongo["MongoDB"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| App setup | Loads env, connects to DB, sets CORS, JSON and cookie parsing, mounts routes, starts listening | `MERN_Boilerplate/server/index.js` |
| DB connection | Connects with `MONGO_URI` and exits the process on failure | `MERN_Boilerplate/server/config/db.js` |
| Routes | Maps the four auth URLs to controllers and middleware | `MERN_Boilerplate/server/routes/auth.routes.js` |
| Controllers | Register, login, logout and current user logic | `MERN_Boilerplate/server/controllers/auth.controller.js` |
| Middleware | Reads the `token` cookie, verifies the JWT, loads the user | `MERN_Boilerplate/server/middleware/auth.middleware.js` |
| Model | User schema, password hash on save, password check | `MERN_Boilerplate/server/models/user.model.js` |
| Utility | Signs the JWT and sets the cookie | `MERN_Boilerplate/server/utils/generateToken.js` |

## Level 2: Client

```mermaid
flowchart TD
  Main["main.jsx entry"] -->|"renders"| App["App.jsx"]
  Auth["context AuthContext.jsx"] -->|"get post"| Api["api axios.js"]
  Guard["routes ProtectedRoute.jsx"] -->|"useAuth"| Auth
  App -.->|"not used yet"| Auth
  App -.->|"not used yet"| Guard
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Mounts the React tree in strict mode | `MERN_Boilerplate/client/src/main.jsx` |
| Root component | Currently the Vite starter page | `MERN_Boilerplate/client/src/App.jsx` |
| Auth context | Holds `user`, `loading`, `login` and `logout`. Calls the current-user route on mount. | `MERN_Boilerplate/client/src/context/AuthContext.jsx` |
| API instance | Axios with `VITE_API_URL` and `withCredentials` | `MERN_Boilerplate/client/src/api/axios.js` |
| Route guard | Shows "Loading" or redirects to the login page when there is no user | `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx` |

The dashed lines show parts that exist but are not connected yet. `AuthProvider` and `ProtectedRoute` are not used in `MERN_Boilerplate/client/src/App.jsx` or `MERN_Boilerplate/client/src/main.jsx`.
