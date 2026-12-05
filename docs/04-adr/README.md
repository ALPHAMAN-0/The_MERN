# Architecture Decision Records

This folder records the significant technical decisions of the MERN Boilerplate in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.
The format is described in [template.md](template.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-mongodb-with-mongoose.md) | Store data in MongoDB through Mongoose | accepted | 2026-05-26 |
| [0003](0003-authenticate-with-jwt-in-httponly-cookies.md) | Keep the login session in a signed JWT inside an httpOnly cookie | accepted | 2026-05-26 |
| [0004](0004-layered-express-api.md) | Organise the Express API in routes, controllers, middleware and models | accepted | 2026-05-26 |
| [0005](0005-separate-client-and-server-with-docker-compose.md) | Run the client, the server and MongoDB as separate services with Docker Compose | accepted | 2026-05-26 |
| [0006](0006-build-the-client-as-a-react-spa-with-vite.md) | Build the client as a React single-page app with Vite | accepted | 2026-05-26 |

ADRs 0002 to 0006 were backfilled from the code. Their dates are the first git commit that
added the code the decision shaped (commit `5fe310f`, 2026-05-26). ADR-0001 is dated by the
commit that first added this folder.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
