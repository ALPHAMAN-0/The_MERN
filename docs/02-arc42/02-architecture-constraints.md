# 2. Architecture constraints

This section lists the limits the code and the environment place on the design. Versions are
taken from the manifests.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Node.js 20 or later | Both Dockerfiles use `node:20-alpine`; README states Node.js 20+ |
| ES modules only (`"type": "module"`) | `MERN_Boilerplate/server/package.json` and `MERN_Boilerplate/client/package.json`. Use `import` and `export`, not `require` |
| Express 5 (`^5.2.1`) | `MERN_Boilerplate/server/package.json`. Rejected promises in route handlers go to Express error handling |
| Mongoose 9 (`^9.6.2`) with MongoDB 7 | `MERN_Boilerplate/server/package.json`, `MERN_Boilerplate/docker-compose.yml` (`mongo:7`) |
| React 19 with Vite 8 | `MERN_Boilerplate/client/package.json` (`react ^19.2.6`, `vite ^8.0.12`) |
| React Router DOM 7 declared, but no router is mounted | `MERN_Boilerplate/client/package.json`; `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx` imports `Navigate` from it |
| Client and server on different origins | `MERN_Boilerplate/server/index.js` (CORS with `credentials`), `MERN_Boilerplate/client/src/api/axios.js` (`withCredentials`). Cookies need CORS with credentials and a matching `CLIENT_URL` |
| Configuration through environment variables | The server reads `process.env`; the client reads `import.meta.env` with the `VITE_` prefix |
| Server port 5000 is used by AirPlay on macOS | README. Compose maps host port 5050 to container port 5000 |
| Client Dockerfile installs with `--legacy-peer-deps` | `MERN_Boilerplate/client/Dockerfile` |

## Organisational constraints

- Dependencies are locked with npm lock files: `MERN_Boilerplate/client/package-lock.json` and
  `MERN_Boilerplate/server/package-lock.json`. Use npm.
- No CI workflow exists. There is no `.github/workflows` folder. Checks run only when a
  developer runs them.
- Secrets are kept in local `.env` files. The root `.gitignore` lists `.env`, so these files
  are not tracked.
- The README links to a `LICENSE` file (MIT). No such file is in the repository.

## Conventions observed in the code

- File names carry a role suffix, for example `MERN_Boilerplate/server/controllers/auth.controller.js`
  and `MERN_Boilerplate/server/middleware/auth.middleware.js`.
- React components use the `.jsx` extension, for example `MERN_Boilerplate/client/src/App.jsx`.
- API routes are mounted under `/api` and a resource name, in `MERN_Boilerplate/server/index.js`.
- Server code uses async and await, and returns JSON responses.
- The client uses one shared Axios instance (`MERN_Boilerplate/client/src/api/axios.js`).
- Style rules come from `MERN_Boilerplate/client/.prettierrc` and `MERN_Boilerplate/client/eslint.config.js`.
  The client also has a legacy `MERN_Boilerplate/client/.eslintrc.cjs`, which the flat config does not use.
  The server has no linter or formatter configuration.

**Evidence:** `MERN_Boilerplate/server/package.json`, `MERN_Boilerplate/client/package.json`,
`MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js`,
`MERN_Boilerplate/docker-compose.yml`, `MERN_Boilerplate/client/Dockerfile`, `README.md`, `.gitignore`
