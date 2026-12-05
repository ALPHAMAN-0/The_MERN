# 1. Introduction and goals

The MERN Boilerplate is a full-stack starter app. It gives a new project a working login
(register, login, logout, current user), a React client, an Express API and a MongoDB database,
with Docker Compose to run them together. The README calls it production-ready. This
documentation does not verify that claim: nothing in the repository has been run or tested.

## Requirements overview

The system does what the code in `MERN_Boilerplate/` does today:

- Registers a user with name, email and password, and logs them in (`POST /api/auth/register`, `POST /api/auth/login`).
- Logs out by clearing the session cookie (`POST /api/auth/logout`).
- Returns the current user for a valid session (`GET /api/auth/me`).
- Hashes passwords with bcrypt before they are saved, and stores the session token in an httpOnly cookie.
- Starts MongoDB, the API and the client with one Docker Compose file.
- Provides an auth context and a route guard in the client. Neither is wired into the running app yet.

The full list with IDs is in the [requirements traceability matrix](../05-rtm/README.md).
The main requirements are FR-01 to FR-05, FR-09 and NFR-01, NFR-02 and NFR-04.

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Evidence and requirement |
|----------|--------------------------|------------|--------------------------|
| 1 | Security | Passwords and sessions must be protected (the README says the token is kept out of localStorage, against XSS). | Bcrypt hash, httpOnly cookie, CORS limited to one origin. NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)), NFR-02, NFR-03 |
| 2 | Operability | A developer should start the whole stack with one command (README: Docker Setup). | Compose file with three services. NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Maintainability | Keep the code small and readable for learners (the README is aimed at learners). (inferred) | One file per role, a layered API. NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability (client style) | One code style for the client, checked by ESLint and Prettier. | `MERN_Boilerplate/client/eslint.config.js`, `MERN_Boilerplate/client/.prettierrc`. NFR-06 |

No performance, availability or uptime target is stated in the repository.

## Stakeholders

| Role | Expectation |
|------|-------------|
| Developer learning MERN | A clean reference for auth, routes and Docker (from the README) |
| Team starting a new project | Skip the repeated setup for auth, CORS, env config and Docker (from the README) |
| Maintainer | Keep the boilerplate correct and documented (inferred) |

## Related documents

- [Requirements traceability matrix](../05-rtm/README.md)
- [Architecture decision records](../04-adr/README.md)
- [C4 model](../03-c4-model/README.md)

**Evidence:** `README.md`, `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/server/routes/auth.routes.js`,
`MERN_Boilerplate/client/src/context/AuthContext.jsx`, `MERN_Boilerplate/docker-compose.yml`
