# Requirements traceability matrix

The requirements below come from the README (features, authentication flow, Docker setup and the
planned-improvements list) and from behaviour the code shows (marked `Inferred from code`). They
were traced against commit `3e0c31d` on 2026-12-06. Nothing was run. Status describes the code, not
the tests.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | A visitor can register with name, email and password | `README.md` (Features, API endpoints) | [§6 Scenario 1](../02-arc42/06-runtime-view.md#scenario-1-register), [C4 L3](../03-c4-model/03-component.md#api-server) | `MERN_Boilerplate/server/controllers/auth.controller.js`, `MERN_Boilerplate/server/routes/auth.routes.js` | None (no automated test) | Implemented |
| FR-02 | A user can log in with email and password and gets a session cookie | `README.md` (Authentication Flow) | [§6 Scenario 2](../02-arc42/06-runtime-view.md#scenario-2-log-in), [ADR-0003](../04-adr/0003-authenticate-with-jwt-in-httponly-cookies.md) | `MERN_Boilerplate/server/controllers/auth.controller.js`, `MERN_Boilerplate/server/utils/generateToken.js` | None (no automated test) | Implemented |
| FR-03 | A user can log out, which clears the session cookie | `README.md` (Authentication Flow) | [§6 Logout](../02-arc42/06-runtime-view.md#logout) | `MERN_Boilerplate/server/controllers/auth.controller.js` | None (no automated test) | Implemented |
| FR-04 | A logged-in user can read their own profile through GET on /api/auth/me | `README.md` (API endpoints) | [§6 Scenario 3](../02-arc42/06-runtime-view.md#scenario-3-read-the-current-user) | `MERN_Boilerplate/server/controllers/auth.controller.js`, `MERN_Boilerplate/server/routes/auth.routes.js` | None (no automated test) | Implemented |
| FR-05 | The protected route GET /api/auth/me rejects requests without a valid token | `README.md` (Authentication Flow) | [§8 Authentication](../02-arc42/08-crosscutting-concepts.md#authentication), [ADR-0003](../04-adr/0003-authenticate-with-jwt-in-httponly-cookies.md) | `MERN_Boilerplate/server/middleware/auth.middleware.js` | None (no automated test) | Implemented |
| FR-06 | The client keeps the current user in a shared auth context with `user`, `login`, `logout` and `loading` | `README.md` (Features, Auth Context) | [§5 Client](../02-arc42/05-building-block-view.md#level-2-client-web-app) | `MERN_Boilerplate/client/src/context/AuthContext.jsx` | None (no automated test) | Partial |
| FR-07 | The client redirects users who are not logged in to the login page | `README.md` (Features, Project structure) | [§5 Client](../02-arc42/05-building-block-view.md#level-2-client-web-app) | `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx` | None (no automated test) | Partial |
| FR-08 | The client has login and register screens | `README.md` (Authentication Flow: "User submits login form") | [§5 Client](../02-arc42/05-building-block-view.md#level-2-client-web-app) | Not present. `MERN_Boilerplate/client/src/App.jsx` is the Vite starter page. | None (no automated test) | Not implemented |
| FR-09 | Stores user accounts in MongoDB with a unique email | `README.md` (Features, Mongoose ODM) | [§8 Validation](../02-arc42/08-crosscutting-concepts.md#validation), [ADR-0002](../04-adr/0002-use-mongodb-with-mongoose.md) | `MERN_Boilerplate/server/models/user.model.js`, `MERN_Boilerplate/server/config/db.js` | None (no automated test) | Implemented |
| FR-10 | Refresh token rotation | `README.md` (Planned Improvements) | [ADR-0003](../04-adr/0003-authenticate-with-jwt-in-httponly-cookies.md) | Not present | None (no automated test) | Not implemented |
| FR-11 | Role-based access control | `README.md` (Planned Improvements) | [§8 Authorization](../02-arc42/08-crosscutting-concepts.md#authorization) | Not present | None (no automated test) | Not implemented |
| FR-12 | Email verification on register | `README.md` (Planned Improvements) | [§6 Scenario 1](../02-arc42/06-runtime-view.md#scenario-1-register) | Not present | None (no automated test) | Not implemented |
| FR-13 | Password reset by email | `README.md` (Planned Improvements) | [§8 Authentication](../02-arc42/08-crosscutting-concepts.md#authentication) | Not present | None (no automated test) | Not implemented |
| FR-14 | The client sends API requests to the URL in `VITE_API_URL`, with cookies, through one Axios instance | `README.md` (Features, Axios Instance) | [§5 Client](../02-arc42/05-building-block-view.md#level-2-client-web-app), [C4 L3](../03-c4-model/03-component.md#client-web-app) | `MERN_Boilerplate/client/src/api/axios.js` | None (no automated test) | Implemented |
| FR-15 | Registering with an email that already exists is rejected with 400 | `Inferred from code` | [§6 Scenario 1](../02-arc42/06-runtime-view.md#scenario-1-register) | `MERN_Boilerplate/server/controllers/auth.controller.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Passwords are stored as bcrypt hashes | `README.md` (Features, Mongoose ODM) | [§8 Passwords](../02-arc42/08-crosscutting-concepts.md#passwords), [QS-01](../02-arc42/10-quality-requirements.md) | `MERN_Boilerplate/server/models/user.model.js` | None (no automated test) | Implemented |
| NFR-02 | The session token is in an httpOnly cookie with sameSite strict | `README.md` (Features, Tech Stack) | [§8 Authentication](../02-arc42/08-crosscutting-concepts.md#authentication), [ADR-0003](../04-adr/0003-authenticate-with-jwt-in-httponly-cookies.md), [QS-02](../02-arc42/10-quality-requirements.md) | `MERN_Boilerplate/server/utils/generateToken.js` | None (no automated test) | Implemented |
| NFR-03 | CORS allows only the client origin, with credentials | `Inferred from code` | [§8 CORS and cookies](../02-arc42/08-crosscutting-concepts.md#cors-and-cookies), [QS-04](../02-arc42/10-quality-requirements.md) | `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js` | None (no automated test) | Implemented |
| NFR-04 | One command starts MongoDB, the server and the client | `README.md` (Docker Setup) | [§7 Deployment](../02-arc42/07-deployment-view.md), [ADR-0005](../04-adr/0005-separate-client-and-server-with-docker-compose.md) | `MERN_Boilerplate/docker-compose.yml`, `MERN_Boilerplate/server/Dockerfile`, `MERN_Boilerplate/client/Dockerfile` | None (no automated test) | Implemented |
| NFR-05 | Configuration comes from environment variables, with client variables prefixed `VITE_` | `README.md` (Environment Config) | [§7 Configuration](../02-arc42/07-deployment-view.md#configuration) | `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js` | None (no automated test) | Implemented |
| NFR-06 | Client code follows one style, checked by ESLint and Prettier | `README.md` (ESLint + Prettier) | [§10](../02-arc42/10-quality-requirements.md) | `MERN_Boilerplate/client/eslint.config.js`, `MERN_Boilerplate/client/.prettierrc` | None (no automated test) | Implemented |
| NFR-07 | Rate limiting on the API | `README.md` (Planned Improvements) | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-03) | Not present | None (no automated test) | Not implemented |
| NFR-08 | CI/CD pipeline with GitHub Actions | `README.md` (Planned Improvements) | [§7 Build and CI](../02-arc42/07-deployment-view.md#build-and-ci) | Not present | None (no automated test) | Not implemented |
| NFR-09 | Production Nginx reverse proxy | `README.md` (Planned Improvements) | [§7 Hosting](../02-arc42/07-deployment-view.md#hosting) | Not present | None (no automated test) | Not implemented |
| NFR-10 | API documentation with Swagger or OpenAPI | `README.md` (Planned Improvements) | [§3 Scope](../02-arc42/03-context-and-scope.md#scope) | Not present | None (no automated test) | Not implemented |
| NFR-11 | Database data survives container restarts in the named volume `mongo_data` | `README.md` (Docker Setup) | [§8 Persistence](../02-arc42/08-crosscutting-concepts.md#persistence), [C4 Deployment](../03-c4-model/05-deployment.md) | `MERN_Boilerplate/docker-compose.yml` | None (no automated test) | Implemented |
| NFR-12 | API responses never include the password hash | `Inferred from code` | [§8 Passwords](../02-arc42/08-crosscutting-concepts.md#passwords) | `MERN_Boilerplate/server/middleware/auth.middleware.js`, `MERN_Boilerplate/server/controllers/auth.controller.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 27 (15 FR, 12 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 16 / 2 / 9 / 0 / 0 |

## Gaps

- **No automated test:** all 27 requirements. The server `test` script is a placeholder that exits with an error.
- **Stated but not implemented:** FR-08 (login and register screens; the README's auth flow starts at a
  form that does not exist), FR-10 to FR-13 and NFR-07 to NFR-10 (listed under Planned Improvements).
- **Partial:** FR-06 (`AuthProvider` is not mounted in `MERN_Boilerplate/client/src/main.jsx` or
  `MERN_Boilerplate/client/src/App.jsx`); FR-07 (no router is mounted and no login page exists, so
  the redirect has no target).
- **Missing from the README:** the README's folder layout and image links refer to files that do not
  exist (license file, `.dockerignore`, `docs/architecture.png`, client `components`, `hooks` and `pages`
  folders). These are not requirements, so no rows were added; see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) R-05 and R-16.
- **New rows in this run:** FR-14, FR-15, NFR-11 and NFR-12. No existing ID was renumbered or changed in meaning.
