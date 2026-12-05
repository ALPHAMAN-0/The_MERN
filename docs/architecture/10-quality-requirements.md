# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
  Q["Quality"] --> S["Security"]
  Q --> O["Operability"]
  Q --> M["Maintainability"]
  Q --> T["Testability"]
  S --> S1["Passwords hashed"]
  S --> S2["Token not readable by JavaScript"]
  S --> S3["CORS limited to one origin"]
  O --> O1["One command starts the stack"]
  O --> O2["Config through env variables"]
  M --> M1["Lint and format rules"]
  M --> M2["One file per role"]
  T --> T1["No automated tests yet"]
```

## Quality scenarios
No performance, availability or uptime targets are documented. None are invented here.

| ID | Quality | Scenario | Measure from the code | Status |
|----|---------|----------|-----------------------|--------|
| QS-01 | Security | A user registers with a password. The database never holds the plain password. | Hash with bcryptjs, cost 10, in `MERN_Boilerplate/server/models/user.model.js` | Implemented |
| QS-02 | Security | A script in the browser tries to read the login token. | Cookie has `httpOnly` set (`MERN_Boilerplate/server/utils/generateToken.js`) | Implemented |
| QS-03 | Security | A login with a wrong password or unknown email is answered. | Same 401 message in both cases (`MERN_Boilerplate/server/controllers/auth.controller.js`) | Implemented |
| QS-04 | Security | A request comes from an origin other than the client. | CORS allows only the `CLIENT_URL` origin (`MERN_Boilerplate/server/index.js`) | Implemented |
| QS-05 | Operability | A developer starts MongoDB, the server and the client. | One Compose file with three services (`MERN_Boilerplate/docker-compose.yml`) | Implemented, not run in this review |
| QS-06 | Maintainability | A developer runs lint on the client. | `npm run lint` with `MERN_Boilerplate/client/eslint.config.js` | Implemented, not run in this review |
| QS-07 | Testability | A developer runs the test suite. | `npm test` in `MERN_Boilerplate/server/package.json` prints an error and exits | Not implemented |

## Notes
- QS-03 hides which email exists at login. Registration still reveals it, because the duplicate email message is explicit.
- Status "not run in this review" means the file exists but nothing was executed.
