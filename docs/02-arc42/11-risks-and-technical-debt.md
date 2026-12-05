# 11. Risks and technical debt

This section lists the real gaps found in the code, the README and the configuration, highest
priority first. Nothing here has been run or tested.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | No automated tests. The server `test` script is a placeholder. | `MERN_Boilerplate/server/package.json` | Changes in one layer can break another without notice | Add a test runner and tests for the auth endpoints and the middleware |
| R-02 | Request fields are not type-checked. An object in place of a string may reach the database query (possible NoSQL operator injection; not tested). | `MERN_Boilerplate/server/controllers/auth.controller.js` passes `req.body` email to `findOne` | Possible unauthorised query shape | Validate `name`, `email` and `password` as strings, for example with a validation library |
| R-03 | No rate limiting on login or register. | No limiter in `MERN_Boilerplate/server/index.js`; the README lists it as planned | Password guessing is not slowed down | Add express-rate-limit on the auth routes, as the README suggests |
| R-04 | The client is not wired. The app shows the Vite starter page; the auth context and route guard are not mounted; there is no login or register screen. | `MERN_Boilerplate/client/src/App.jsx`, `MERN_Boilerplate/client/src/main.jsx` | The client cannot use the auth API yet | Add a router, mount `AuthProvider`, build the login and register screens |
| R-05 | Files the README refers to are missing: the license file, a Docker ignore file, the architecture image in the docs folder, and the client `components`, `hooks` and `pages` folders. | README folder layout and image link | Broken links; misleading layout | Add the files or remove the references |
| R-06 | The server starts listening before the database connects. Early requests may fail. | `MERN_Boilerplate/server/index.js` calls `connectDB()` without awaiting it | Requests before the connection fails with errors | Start listening after the connection succeeds |
| R-07 | `JWT_SECRET`, `JWT_EXPIRES_IN` and `CLIENT_URL` are not checked at start-up. A missing value fails at the first request. | `MERN_Boilerplate/server/utils/generateToken.js`, `MERN_Boilerplate/server/middleware/auth.middleware.js` | Hard-to-find errors at run time | Check required variables at start-up and exit with a clear message |
| R-08 | Logout does not revoke the token. A copied token works until it expires. | `MERN_Boilerplate/server/controllers/auth.controller.js` | A stolen token stays valid | Add a token version or a denylist, as part of refresh token rotation |
| R-09 | The cookie lifetime is fixed at 7 days. `JWT_EXPIRES_IN` can set a different token lifetime. | `MERN_Boilerplate/server/utils/generateToken.js` | Cookie and token can expire at different times | Set `maxAge` from the same value as the token lifetime |
| R-10 | No error-handling middleware. Unhandled errors use the Express default output. | `MERN_Boilerplate/server/index.js` | Error responses are not consistent | Add a final error handler that returns a fixed JSON error |
| R-11 | The MongoDB service in Compose has no credentials and is published on the host. | `MERN_Boilerplate/docker-compose.yml` | Anyone who can reach the host port can use the database | Set root credentials, and do not publish the port unless it is needed |
| R-12 | Both Dockerfiles run development servers. No production image exists. | `MERN_Boilerplate/server/Dockerfile`, `MERN_Boilerplate/client/Dockerfile` | Not suitable for production as is | Add a production build stage and a static file server for the client |
| R-13 | The client Dockerfile uses `--legacy-peer-deps`, which hides peer dependency conflicts. | `MERN_Boilerplate/client/Dockerfile` | Conflicts go unnoticed | Fix the peer conflicts and remove the flag |
| R-14 | The server has no lint or format setup. | No server lint file in `MERN_Boilerplate/server/` | Style drifts between client and server | Add ESLint and Prettier to the server, as in the client |
| R-15 | The README's Docker run section contains a personal local path. The public repository therefore shows a local folder name. | `README.md` (Docker Compose run plan) | Exposes a local detail | Replace it with a relative path. This document does not copy it |
| R-16 | Documentation drift: the README lists `lint:fix` and `format` scripts and a `docs/architecture.png` image that the repository does not have. The client has two ESLint configs (`eslint.config.js` and the legacy `.eslintrc.cjs`). | `README.md`, `MERN_Boilerplate/client/package.json`, `MERN_Boilerplate/client/.eslintrc.cjs` | Readers run commands that do not exist | Update the README; remove the legacy config if it is not used |
| R-17 | Commit history contains injected files that were later removed (commits `2f62032`, 2026-10-31, and `5a748fc`, 2026-11-01). The removed files are still in the git history of this public repository. | `git log` for `MERN_Boilerplate/client/vite.config.js`; the removed `init` files under the server and client folders and the `.vscode` task files (deleted in the two commits above) | Anyone who clones the history can see the removed content | Rewrite the history only with the owner's agreement; check dependencies and local machines that ran the earlier code |

## Secrets check

No real secret value was found in the current tree or in the commits checked with a credential
pattern scan (the only matches were SVG path data). The README shows placeholder values for the
JWT secret and example login data. No env files are tracked.
