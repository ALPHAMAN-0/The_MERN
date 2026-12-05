# Requirements traceability matrix

**Date**: 2026-12-05

## Where the requirements come from
- `README.md` in the repository root: features, the auth flow, the planned improvements list and the Docker setup.
- `Inferred from code`: behaviour that the code shows but the README does not state.

## Status legend
- **Implemented**: the code for the requirement exists. Nothing was run.
- **Partial**: some of the code exists, but part of the requirement is missing or not connected.
- **Not implemented**: the README describes it, but the code does not have it.
- **Unverified**: cannot be decided from reading the code.

Verification: no automated test exists in the repository. The `npm test` script in `MERN_Boilerplate/server/package.json` is a placeholder. So every row shows `None (no automated test)`.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | A visitor can register with name, email and password | `README.md` (Features, API endpoints) | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `MERN_Boilerplate/server/controllers/auth.controller.js`, `MERN_Boilerplate/server/routes/auth.routes.js` | None (no automated test) | Implemented |
| FR-02 | A user can log in with email and password and gets a session cookie | `README.md` (Authentication Flow) | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-authenticate-with-jwt-in-httponly-cookies.md) | `MERN_Boilerplate/server/controllers/auth.controller.js`, `MERN_Boilerplate/server/utils/generateToken.js` | None (no automated test) | Implemented |
| FR-03 | A user can log out, which clears the session cookie | `README.md` (Authentication Flow) | [§6](../architecture/06-runtime-view.md) | `MERN_Boilerplate/server/controllers/auth.controller.js` | None (no automated test) | Implemented |
| FR-04 | A logged-in user can read their own profile through GET on /api/auth/me | `README.md` (API endpoints) | [§6](../architecture/06-runtime-view.md) | `MERN_Boilerplate/server/controllers/auth.controller.js`, `MERN_Boilerplate/server/routes/auth.routes.js` | None (no automated test) | Implemented |
| FR-05 | Protected server routes reject requests without a valid token | `README.md` (Authentication Flow) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-authenticate-with-jwt-in-httponly-cookies.md) | `MERN_Boilerplate/server/middleware/auth.middleware.js` | None (no automated test) | Implemented |
| FR-06 | The client keeps the current user in a shared auth context with `user`, `login`, `logout` and `loading` | `README.md` (Features, Auth Context) | [§5](../architecture/05-building-block-view.md) | `MERN_Boilerplate/client/src/context/AuthContext.jsx` | None (no automated test) | Partial |
| FR-07 | The client redirects users who are not logged in to the login page | `README.md` (Features, Project structure) | [§5](../architecture/05-building-block-view.md) | `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx` | None (no automated test) | Partial |
| FR-08 | The client has login and register screens | `README.md` (Authentication Flow: "User submits login form") | [§5](../architecture/05-building-block-view.md) | Not present. `MERN_Boilerplate/client/src/App.jsx` is the Vite starter page. | None (no automated test) | Not implemented |
| FR-09 | Stores user accounts in MongoDB with a unique email | `README.md` (Features, Mongoose ODM) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0002](../adr/0002-use-mongodb-with-mongoose.md) | `MERN_Boilerplate/server/models/user.model.js`, `MERN_Boilerplate/server/config/db.js` | None (no automated test) | Implemented |
| FR-10 | Refresh token rotation | `README.md` (Planned Improvements) | [ADR-0003](../adr/0003-authenticate-with-jwt-in-httponly-cookies.md) | Not present | None (no automated test) | Not implemented |
| FR-11 | Role-based access control | `README.md` (Planned Improvements) | [§8](../architecture/08-crosscutting-concepts.md) | Not present | None (no automated test) | Not implemented |
| FR-12 | Email verification on register | `README.md` (Planned Improvements) | [§6](../architecture/06-runtime-view.md) | Not present | None (no automated test) | Not implemented |
| FR-13 | Password reset by email | `README.md` (Planned Improvements) | [§8](../architecture/08-crosscutting-concepts.md) | Not present | None (no automated test) | Not implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Passwords are stored as bcrypt hashes | `README.md` (Features, Mongoose ODM) | [§8](../architecture/08-crosscutting-concepts.md), [QS-01](../architecture/10-quality-requirements.md) | `MERN_Boilerplate/server/models/user.model.js` | None (no automated test) | Implemented |
| NFR-02 | The session token is in an httpOnly cookie with sameSite strict | `README.md` (Features, Tech Stack) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-authenticate-with-jwt-in-httponly-cookies.md), [QS-02](../architecture/10-quality-requirements.md) | `MERN_Boilerplate/server/utils/generateToken.js` | None (no automated test) | Implemented |
| NFR-03 | CORS allows only the client origin, with credentials | `Inferred from code` | [§8](../architecture/08-crosscutting-concepts.md), [QS-04](../architecture/10-quality-requirements.md) | `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js` | None (no automated test) | Implemented |
| NFR-04 | One command starts MongoDB, the server and the client | `README.md` (Docker Setup) | [§7](../architecture/07-deployment-view.md), [ADR-0005](../adr/0005-separate-client-and-server-with-docker-compose.md) | `MERN_Boilerplate/docker-compose.yml`, `MERN_Boilerplate/server/Dockerfile`, `MERN_Boilerplate/client/Dockerfile` | None (no automated test) | Implemented |
| NFR-05 | Configuration comes from environment variables, with client variables prefixed `VITE_` | `README.md` (Environment Config) | [§7](../architecture/07-deployment-view.md) | `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js` | None (no automated test) | Implemented |
| NFR-06 | Client code follows one style, checked by ESLint and Prettier | `README.md` (ESLint + Prettier) | [§10](../architecture/10-quality-requirements.md) | `MERN_Boilerplate/client/eslint.config.js`, `MERN_Boilerplate/client/.prettierrc` | None (no automated test) | Implemented |
| NFR-07 | Rate limiting on the API | `README.md` (Planned Improvements) | [§11](../architecture/11-risks-and-technical-debt.md) (R-03) | Not present | None (no automated test) | Not implemented |
| NFR-08 | CI/CD pipeline with GitHub Actions | `README.md` (Planned Improvements) | [§7](../architecture/07-deployment-view.md) | Not present | None (no automated test) | Not implemented |
| NFR-09 | Production Nginx reverse proxy | `README.md` (Planned Improvements) | [§7](../architecture/07-deployment-view.md) | Not present | None (no automated test) | Not implemented |
| NFR-10 | API documentation with Swagger or OpenAPI | `README.md` (Planned Improvements) | [§3](../architecture/03-context-and-scope.md) | Not present | None (no automated test) | Not implemented |

## Coverage summary
- Functional requirements: 13 (FR-01 to FR-13).
- Non-functional requirements: 10 (NFR-01 to NFR-10).
- Requirements with automated tests: 0 of 23.
- Implemented: 12 (FR-01 to FR-05, FR-09, NFR-01 to NFR-06). Nothing was run, so these are code-level findings only.
- Partial: 2 (FR-06, FR-07).
- Not implemented: 9 (FR-08, FR-10 to FR-13, NFR-07 to NFR-10).
- Unverified: 0.

## Gaps
### Requirements without tests
All 23 requirements have no automated test. The server `test` script prints an error and exits.

### Partial requirements
- FR-06: `AuthProvider` is not mounted in `MERN_Boilerplate/client/src/main.jsx` or `MERN_Boilerplate/client/src/App.jsx`.
- FR-07: no router is set up and no login page exists.

### Documented features missing from the code
- FR-08: login and register screens. The README's auth flow starts with "User submits login form", but no such screen exists.
- FR-07: the login redirect has no target page and no router.
- FR-10 to FR-13 and NFR-07 to NFR-10: listed under Planned Improvements in the README.
- README references to a license file, a Docker ignore file, an architecture image in the docs folder, and client components, hooks and pages folders. None of these exist in the repository.
