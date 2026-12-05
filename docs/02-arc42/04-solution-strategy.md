# 4. Solution strategy

This section lists the main technology choices and how the quality goals of §1 are met. Each
choice that is a recorded decision links to its ADR.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| One language on client and server | JavaScript with ES modules, on Node.js 20 (inferred as the reason) | Not recorded as an ADR |
| A React client with fast dev tooling | React 19 with Vite 8 | [ADR-0006](../04-adr/0006-build-the-client-as-a-react-spa-with-vite.md) |
| A small HTTP API | Express 5 with JSON over HTTP | Not recorded as an ADR (inferred reason: small, common Node framework) |
| Layout of the API | Layers: routes, controllers, middleware, models, utils | [ADR-0004](../04-adr/0004-layered-express-api.md) |
| Store user data | MongoDB through Mongoose | [ADR-0002](../04-adr/0002-use-mongodb-with-mongoose.md) |
| Keep the session secure (goal 1) | Signed JWT in an httpOnly cookie with `sameSite: strict` | [ADR-0003](../04-adr/0003-authenticate-with-jwt-in-httponly-cookies.md) |
| Protect passwords (goal 1) | bcryptjs hash on save, cost 10, in the User Model | [§8 Passwords](08-crosscutting-concepts.md#passwords) |
| Limit cross-origin access (goal 1) | CORS allows only `CLIENT_URL`, with credentials | [§8 CORS and cookies](08-crosscutting-concepts.md#cors-and-cookies) |
| Start everything with one command (goal 2) | Docker Compose with three services | [ADR-0005](../04-adr/0005-separate-client-and-server-with-docker-compose.md) |
| One code style for the client (goal 4) | ESLint flat config and Prettier | [§10](10-quality-requirements.md) |

## Structure

The repository has one client folder and one server folder, both inside `MERN_Boilerplate/`.
The client and the server share no code. They talk only over HTTP.

## Open choices

- Token refresh, roles, email flows, rate limiting and deployment are planned but not built. See
  the [traceability matrix](../05-rtm/README.md).
- No test framework is chosen. The server `test` script is a placeholder that exits with an error.

**Evidence:** `MERN_Boilerplate/client/package.json`, `MERN_Boilerplate/server/package.json`,
`MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/docker-compose.yml`, `README.md`
