# 10. Quality requirements

This section ties the quality goals of §1 to scenarios that can be checked in the code. Quality
scenarios list only measures the repository states. No performance, availability or uptime target
is documented, so none is invented here.

## Quality tree

```mermaid
flowchart LR
  Q["Quality"] --> S["Security"]
  Q --> O["Operability"]
  Q --> M["Maintainability"]
  Q --> T["Testability"]
  S --> QS01["QS-01 Passwords hashed"]
  S --> QS02["QS-02 Token not readable by JavaScript"]
  S --> QS03["QS-03 Same login error for both cases"]
  S --> QS04["QS-04 CORS limited to one origin"]
  O --> QS05["QS-05 One command starts the stack"]
  M --> QS06["QS-06 Lint on the client"]
  T --> QS07["QS-07 No automated tests yet"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Security | A user registers with a password; the database never holds the plain password. | Hash with bcryptjs, cost 10, in `MERN_Boilerplate/server/models/user.model.js`. Status: Implemented | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Security | A script in the browser tries to read the login token. | Cookie has `httpOnly` set in `MERN_Boilerplate/server/utils/generateToken.js`. Status: Implemented | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Security | A login with a wrong password or an unknown email is answered. | Same 401 message in both cases in `MERN_Boilerplate/server/controllers/auth.controller.js`. Status: Implemented | FR-02 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Security | A request comes from an origin other than the client. | CORS allows only the `CLIENT_URL` origin in `MERN_Boilerplate/server/index.js`. Status: Implemented | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Operability | A developer starts MongoDB, the server and the client. | One Compose file with three services in `MERN_Boilerplate/docker-compose.yml`. Status: Implemented, not run in this review | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Maintainability | A developer runs lint on the client. | `npm run lint` with `MERN_Boilerplate/client/eslint.config.js`. Status: Implemented, not run in this review | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Testability | A developer runs the test suite. | `npm test` in `MERN_Boilerplate/server/package.json` prints an error and exits. Status: Not implemented | None (no requirement row) |

## Notes

- QS-03 hides which email exists at login. Registration still reveals it, because the
  duplicate-email message is explicit.
- "Not run in this review" means the file exists but nothing was executed.
- QS-07 has no requirement row: the RTM covers features, not the test setup. See
  [§11](11-risks-and-technical-debt.md), R-01.

**Evidence:** `MERN_Boilerplate/server/models/user.model.js`, `MERN_Boilerplate/server/utils/generateToken.js`,
`MERN_Boilerplate/server/controllers/auth.controller.js`, `MERN_Boilerplate/server/index.js`,
`MERN_Boilerplate/docker-compose.yml`, `MERN_Boilerplate/client/eslint.config.js`, `MERN_Boilerplate/server/package.json`
