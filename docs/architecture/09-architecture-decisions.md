# 9. Architecture decisions

Each decision has its own record in [docs/adr](../adr/README.md). Accepted records are not rewritten. A replaced decision gets a new record.

| ADR | Title | Status | Date | Affects sections |
|-----|-------|--------|------|------------------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 | This whole set |
| [0002](../adr/0002-use-mongodb-with-mongoose.md) | Store data in MongoDB through Mongoose | accepted | unknown | [§4](04-solution-strategy.md), [§8](08-crosscutting-concepts.md) |
| [0003](../adr/0003-authenticate-with-jwt-in-httponly-cookies.md) | Keep the login session in a signed JWT inside an httpOnly cookie | accepted | unknown | [§6](06-runtime-view.md), [§8](08-crosscutting-concepts.md) |
| [0004](../adr/0004-layered-express-api.md) | Organise the Express API in routes, controllers, middleware and models | accepted | unknown | [§5](05-building-block-view.md) |
| [0005](../adr/0005-separate-client-and-server-with-docker-compose.md) | Run the client, the server and MongoDB as separate services with Docker Compose | accepted | unknown | [§7](07-deployment-view.md) |
