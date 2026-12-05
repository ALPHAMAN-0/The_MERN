# ADR-0005: Run the client, the server and MongoDB as separate services with Docker Compose

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows when this was chosen.

## Context
The app has three parts: a React client, an Express server and a MongoDB database. Each needs its own runtime and port. The README asks for a setup that "works the same on every machine". `MERN_Boilerplate/docker-compose.yml` defines the three services. Each app folder has its own Dockerfile.

## Decision
We run the three parts as separate Docker Compose services: `mongo`, `server` and `client`. Both app images use `node:20-alpine`. Both mount their source folder into the container, so code changes show up without a rebuild. The README also documents a run without Docker.

## Alternatives Considered
### Alternative 1: Local installs only
- **Pros**: No Docker needed. Faster file watching on macOS.
- **Cons**: Each developer installs MongoDB and Node by hand.
- **Why not**: The README keeps this path as an option, so it is not removed. (inferred) The Compose file was added to remove the manual setup.

### Alternative 2: One combined image for client and server
- **Pros**: One image to build and run.
- **Cons**: The client and server need different ports and restart cycles.
- **Why not**: (inferred) The repository has two Dockerfiles, one per app.

## Consequences
### Positive
- One command starts the stack: `docker compose up --build` from `MERN_Boilerplate/`.
- Mongo data survives restarts in the `mongo_data` volume.

### Negative
- Both Dockerfiles start development servers (`npm run dev`). They are not production images.
- The server is published on host port 5050. The README explains why, because macOS uses port 5000 for AirPlay.

### Risks
- The MongoDB port is published on the host and no credentials are set in the Compose file. See [§11](../architecture/11-risks-and-technical-debt.md).
