# 11. Risks and technical debt

Each item comes from reading the code or the README. None has been tested or run. Items are listed by rough priority.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | No automated tests. The server `test` script is a placeholder. | `MERN_Boilerplate/server/package.json` | Add a test runner and tests for the auth endpoints and the middleware. |
| R-02 | Request fields are not type-checked. An object in place of a string may reach the database query (possible NoSQL operator injection, not tested). | `MERN_Boilerplate/server/controllers/auth.controller.js` passes `req.body` email to `findOne` | Validate `name`, `email` and `password` as strings, for example with a validation library. |
| R-03 | No rate limiting on login or register. | No limiter in `MERN_Boilerplate/server/index.js`; README lists it as planned | Add express-rate-limit on the auth routes, as the README suggests. |
| R-04 | The client is not wired. The app shows the Vite starter page, and the auth context and route guard are not mounted. The README describes features that are not built. | `MERN_Boilerplate/client/src/App.jsx`, `MERN_Boilerplate/client/src/main.jsx` | Add a router, mount `AuthProvider`, and build the login and register screens. |
| R-05 | Missing files the README refers to: the license file, a Docker ignore file, an architecture image in the docs folder, and the components, hooks and pages folders in the client. | README folder layout and image link | Add the files or remove the references. |
| R-06 | Server starts listening before the database connects. Early requests may fail. | `MERN_Boilerplate/server/index.js` calls `connectDB()` without waiting | Start listening after the connection succeeds. |
| R-07 | `JWT_SECRET` and other variables are not checked at start-up. A missing value fails at the first request. | `MERN_Boilerplate/server/utils/generateToken.js`, `MERN_Boilerplate/server/middleware/auth.middleware.js` | Check required variables at start-up and exit with a clear message. |
| R-08 | Logout does not revoke the token. A copied token works until it expires. | `MERN_Boilerplate/server/controllers/auth.controller.js` | Add a token version or a denylist, as part of refresh token rotation. |
| R-09 | The cookie lifetime is fixed at 7 days. `JWT_EXPIRES_IN` can set a different token lifetime. | `MERN_Boilerplate/server/utils/generateToken.js` | Set `maxAge` from the same value as the token lifetime. |
| R-10 | No error-handling middleware. Unhandled errors use the Express default output. | `MERN_Boilerplate/server/index.js` | Add a final error handler that returns a fixed JSON error. |
| R-11 | The MongoDB service in Compose has no credentials and is published on the host. | `MERN_Boilerplate/docker-compose.yml` | Set root credentials, and do not publish the port unless it is needed. |
| R-12 | Both Dockerfiles run development servers. No production image exists. | `MERN_Boilerplate/server/Dockerfile`, `MERN_Boilerplate/client/Dockerfile` | Add a production build stage and a static file server for the client. |
| R-13 | The client Dockerfile uses `--legacy-peer-deps`. This hides peer dependency conflicts. | `MERN_Boilerplate/client/Dockerfile` | Fix the peer conflicts and remove the flag. |
| R-14 | The server has no lint or format setup. | No server lint file in `MERN_Boilerplate/server/` | Add ESLint and Prettier to the server, as in the client. |
| R-15 | No sensitive data was found in the repository. The README's Docker run section contains a personal local path. | `README.md` in the repository root | Replace it with a relative path. This document does not copy it. |

## Secrets check
No real secret values were seen. The README shows placeholder values for the JWT secret and sample login data. No env files exist in the repository.
