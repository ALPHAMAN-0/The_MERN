# 9. Architecture decisions

Each decision has its own record in [docs/04-adr](../04-adr/README.md). Accepted records are not
rewritten. A replaced decision gets a new record.

| ADR | Title | Status | Date | Affects sections |
|-----|-------|--------|------|------------------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 | This whole set |
| [0002](../04-adr/0002-use-mongodb-with-mongoose.md) | Store data in MongoDB through Mongoose | accepted | 2026-05-26 | [§4](04-solution-strategy.md), [§8](08-crosscutting-concepts.md) |
| [0003](../04-adr/0003-authenticate-with-jwt-in-httponly-cookies.md) | Keep the login session in a signed JWT inside an httpOnly cookie | accepted | 2026-05-26 | [§6](06-runtime-view.md), [§8](08-crosscutting-concepts.md) |
| [0004](../04-adr/0004-layered-express-api.md) | Organise the Express API in routes, controllers, middleware and models | accepted | 2026-05-26 | [§5](05-building-block-view.md) |
| [0005](../04-adr/0005-separate-client-and-server-with-docker-compose.md) | Run the client, the server and MongoDB as separate services with Docker Compose | accepted | 2026-05-26 | [§7](07-deployment-view.md) |
| [0006](../04-adr/0006-build-the-client-as-a-react-spa-with-vite.md) | Build the client as a React single-page app with Vite | accepted | 2026-05-26 | [§4](04-solution-strategy.md), [§5](05-building-block-view.md) |
