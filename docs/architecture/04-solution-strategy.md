# 4. Solution strategy

| Concern | Choice | Reason | Record |
|---------|--------|--------|--------|
| Language | JavaScript with ES modules, on Node.js | One language on client and server. (inferred) | Not recorded as an ADR |
| Client | React 19 with Vite 8 | Fast dev server and a simple React setup. The README lists both. | Not recorded as an ADR |
| API | Express 5 with JSON over HTTP | Small, common Node framework. (inferred) | Not recorded as an ADR |
| Layout of the API | Layers: routes, controllers, middleware, models, utils | Easy to extend one resource at a time | [ADR-0004](../adr/0004-layered-express-api.md) |
| Data store | MongoDB through Mongoose | Schema, validation and hooks in one model | [ADR-0002](../adr/0002-use-mongodb-with-mongoose.md) |
| Session | Signed JWT in an httpOnly cookie | Client JavaScript cannot read the token | [ADR-0003](../adr/0003-authenticate-with-jwt-in-httponly-cookies.md) |
| Passwords | bcryptjs hash on save, cost 10 | Passwords are never stored in plain text | [§8](08-crosscutting-concepts.md) |
| Deployment for local use | Docker Compose with three services | One command starts the stack | [ADR-0005](../adr/0005-separate-client-and-server-with-docker-compose.md) |
| Code quality | ESLint flat config and Prettier | Same style across the client | [§10](10-quality-requirements.md) |

## Structure
The repository has one app folder for the client and one for the server. Both are inside `MERN_Boilerplate/`. The client and server do not share code. They talk only over HTTP.

## Open choices
- Token refresh, roles and email flows are planned but not built. See [the traceability matrix](../requirements/traceability-matrix.md).
- No test framework is chosen. The server `test` script is a placeholder.
