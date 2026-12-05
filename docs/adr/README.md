# Architecture Decision Records

Decisions about the MERN starter app. Format: Nygard style, see [template.md](template.md). Accepted records are not rewritten. A new decision that replaces an old one gets a new record, and the old record's status changes to "superseded by".

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-use-mongodb-with-mongoose.md) | Store data in MongoDB through Mongoose | accepted | unknown |
| [0003](0003-authenticate-with-jwt-in-httponly-cookies.md) | Keep the login session in a signed JWT inside an httpOnly cookie | accepted | unknown |
| [0004](0004-layered-express-api.md) | Organise the Express API in routes, controllers, middleware and models | accepted | unknown |
| [0005](0005-separate-client-and-server-with-docker-compose.md) | Run the client, the server and MongoDB as separate services with Docker Compose | accepted | unknown |

Dates are `unknown` where no file in the repository shows the decision date. All records were backfilled on 2026-12-05 from the code.
