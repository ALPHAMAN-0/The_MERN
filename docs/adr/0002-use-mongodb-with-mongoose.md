# ADR-0002: Store data in MongoDB through Mongoose

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows when this was chosen.

## Context
The app stores users. The server needs a document store with a simple schema and validation. The README asks for MongoDB, either local or in Docker. `MERN_Boilerplate/docker-compose.yml` runs a `mongo:7` container with a named volume. The server reads the connection string from the `MONGO_URI` variable.

## Decision
We store data in MongoDB and access it through Mongoose models. The only model today is `User`, defined in `MERN_Boilerplate/server/models/user.model.js`.

## Alternatives Considered
### Alternative 1: Relational database with an ORM
- **Pros**: Strong schema and relations. Many tutorials and hosting options.
- **Cons**: Needs a separate server and migration tooling. Heavier to run in the Docker setup.
- **Why not**: (inferred) The repository is a MERN stack, and the name and README point to MongoDB.

### Alternative 2: MongoDB driver without an ODM
- **Pros**: Fewer layers. Full control over queries.
- **Cons**: No schema, no timestamps, no pre-save hook. Password hashing would need manual code.
- **Why not**: (inferred) The model file uses schema validation, `timestamps` and a `pre('save')` hook, which Mongoose provides.

## Consequences
### Positive
- Schema rules (required fields, unique email) live in one file.
- The password hook runs on every save that changes the password.

### Negative
- Mongoose is a dependency that the team must learn.
- Request bodies are passed to queries without type checks (see [§11](../architecture/11-risks-and-technical-debt.md)).

### Risks
- The Docker Compose MongoDB service has no credentials in the repository. It is published on host port 27017.
