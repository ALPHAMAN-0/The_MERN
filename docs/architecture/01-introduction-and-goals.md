# 1. Introduction and goals

## Purpose
The_MERN holds one full-stack starter app, the MERN boilerplate in `MERN_Boilerplate/`. It has a React client, an Express API and a MongoDB database. It provides user registration, login, logout and a "current user" endpoint. The README calls it production-ready. This documentation does not verify that claim.

This repository is one project, not a collection of separate practice projects.

## Key features (as in the code)
- Register, log in, log out and read the current user through the /api/auth routes.
- Passwords are hashed with bcrypt before they are saved. See [§8](08-crosscutting-concepts.md).
- The session token is a signed JWT in an httpOnly cookie. See [ADR-0003](../adr/0003-authenticate-with-jwt-in-httponly-cookies.md).
- CORS allows only the origin set in `CLIENT_URL`, with credentials.
- A React client with an Axios instance, an auth context and a route guard component.
- Docker Compose file that starts MongoDB, the server and the client.
- ESLint and Prettier configuration for the client.

## Current state of the client
The client is mostly the Vite starter page. `MERN_Boilerplate/client/src/App.jsx` does not use the auth context or the route guard yet. There are no login or register screens. See [§11](11-risks-and-technical-debt.md).

## Top quality goals
| Priority | Goal | Where it is covered |
|----------|------|---------------------|
| 1 | Keep passwords and sessions secure | [§8](08-crosscutting-concepts.md), [§10](10-quality-requirements.md) |
| 2 | Start the whole stack with one command | [§7](07-deployment-view.md) |
| 3 | Keep the code small and readable for learners | [§4](04-solution-strategy.md), [§5](05-building-block-view.md) |
| 4 | Keep one code style for the client | [§10](10-quality-requirements.md) |

## Stakeholders
| Role | Expectation |
|------|-------------|
| Developers learning MERN | A clean reference for auth, routes and Docker. (From the README.) |
| Teams starting a new project | Skip repeated setup for auth, CORS, env config and Docker. (From the README.) |
| Repository maintainers | Keep the boilerplate correct and documented. |

## Related documents
- [Requirements traceability matrix](../requirements/traceability-matrix.md)
- [Decision records](../adr/README.md)
