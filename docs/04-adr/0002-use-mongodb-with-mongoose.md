---
status: accepted
date: 2026-05-26
decision-makers: project maintainers
---

# Store data in MongoDB through Mongoose

## Context and Problem Statement

The API stores user accounts. It needs a document store with a simple schema, validation and a
hook that hashes passwords before they are saved. The README asks for MongoDB, either local or
in Docker. The server reads the connection string from the `MONGO_URI` variable. Which database
and access layer should it use?

## Decision Drivers

* A simple schema with required fields and a unique email
* Timestamps and a save hook for password hashing
* A MongoDB service that runs in the Docker Compose stack

## Considered Options

* MongoDB through Mongoose
* Relational database with an ORM (inferred)
* MongoDB driver without an ODM

## Decision Outcome

Chosen option: "MongoDB through Mongoose", because the README and the Compose file both name
MongoDB, and Mongoose gives schema validation, `timestamps` and a `pre('save')` hook in one
model.

### Consequences

* Good, because schema rules (required fields, unique email) live in one file,
  `MERN_Boilerplate/server/models/user.model.js`.
* Good, because the password hook runs on every save that changes the password.
* Bad, because Mongoose is a dependency that the team must learn.
* Bad, because request bodies are passed to queries without type checks (see
  [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-02).

### Confirmation

`MERN_Boilerplate/server/package.json` depends on `mongoose`, and the only model file is
`MERN_Boilerplate/server/models/user.model.js`. A new model that uses another data access
library would go against this decision and needs a new ADR.

## Pros and Cons of the Options

### Relational database with an ORM (inferred)

* Good, because it gives a strong schema and relations (inferred).
* Bad, because it needs a separate server and migration tooling, which is heavier in the
  Docker setup (inferred).

### MongoDB driver without an ODM

* Good, because it has fewer layers and full control over queries.
* Bad, because there is no schema, no timestamps and no save hook, so password hashing would
  need manual code.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`MERN_Boilerplate/server/models/user.model.js`, `MERN_Boilerplate/server/package.json`,
`MERN_Boilerplate/server/config/db.js`, `MERN_Boilerplate/docker-compose.yml`, commit `5fe310f`
(2026-05-26). The original reasoning was not recorded; points marked (inferred) are
reconstructed.
