# 2. Architecture constraints

## Technical constraints
| Constraint | Source | Effect |
|------------|--------|--------|
| Node.js 20 or later | README, both Dockerfiles (`node:20-alpine`) | Runtime for server and client tooling |
| ES modules only (`"type": "module"`) | `MERN_Boilerplate/server/package.json`, `MERN_Boilerplate/client/package.json` | Use `import` and `export`, not `require` |
| Express 5 | `MERN_Boilerplate/server/package.json` | Rejected promises in route handlers go to Express error handling |
| Mongoose 9 with MongoDB 7 | `MERN_Boilerplate/server/package.json`, `MERN_Boilerplate/docker-compose.yml` | Schemas and models for data access |
| React 19 with Vite 8 | `MERN_Boilerplate/client/package.json` | Client build and dev server |
| Client and server on different origins | `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js` | Cookies need CORS with credentials and a matching `CLIENT_URL` |
| Configuration through environment variables | `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js` | Server reads `process.env`; client reads `import.meta.env` with the `VITE_` prefix |
| Server port 5000 is taken on macOS by AirPlay | README | Compose maps host port 5050 to container port 5000 |

## Organisational constraints
- Dependencies are locked with npm lock files: `MERN_Boilerplate/client/package-lock.json` and `MERN_Boilerplate/server/package-lock.json`. Use npm.
- No CI workflow exists in the repository. Checks run only when a developer runs them.
- Secrets are kept in local env files. `MERN_Boilerplate/.gitignore` lists the env file pattern.
- The README links to a `LICENSE` file (MIT). No such file is in the repository.

## Conventions observed in the code
- File names carry a role suffix: controller, middleware, model and routes files each end in their role name, for example `MERN_Boilerplate/server/controllers/auth.controller.js`.
- React components use the jsx extension, for example `MERN_Boilerplate/client/src/App.jsx`.
- API routes are mounted under /api and a resource name, in `MERN_Boilerplate/server/index.js`.
- Server code uses async and await, and returns JSON responses.
- The client uses one shared Axios instance.
- Style rules come from `MERN_Boilerplate/client/.prettierrc` and `MERN_Boilerplate/client/eslint.config.js`.
