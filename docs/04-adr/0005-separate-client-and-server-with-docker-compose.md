---
status: accepted
date: 2026-05-26
decision-makers: project maintainers
---

# Run the client, the server and MongoDB as separate services with Docker Compose

## Context and Problem Statement

The app has three parts: a React client, an Express server and a MongoDB database. Each needs
its own runtime and port. The README asks for a setup that works the same on every machine.
How should the three parts be run locally?

## Decision Drivers

* One command starts the whole stack
* The same setup works on every developer machine
* Code edits show up without rebuilding the images

## Considered Options

* Three Compose services: `mongo`, `server`, `client`
* Local installs only
* One combined image for client and server

## Decision Outcome

Chosen option: "Three Compose services", because `MERN_Boilerplate/docker-compose.yml` starts
all three with one command, and each service keeps its own port and restart cycle.

### Consequences

* Good, because one command starts the stack: `docker compose up --build` from `MERN_Boilerplate/`.
* Good, because MongoDB data survives restarts in the `mongo_data` volume.
* Bad, because both Dockerfiles start development servers (`npm run dev`), so they are not
  production images.
* Bad, because the server is published on host port 5050. The README explains why: macOS uses
  port 5000 for AirPlay.
* Risk: the MongoDB port is published on the host, and no credentials are set in the Compose
  file (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-11).

### Confirmation

`MERN_Boilerplate/docker-compose.yml` defines the `mongo`, `server` and `client` services, and
each app folder has its own Dockerfile. A change that merges the services into one would go
against this decision.

## Pros and Cons of the Options

### Local installs only

* Good, because no Docker is needed, and file watching on macOS is faster.
* Bad, because each developer installs MongoDB and Node by hand. The README keeps this path as
  an option, so it is not removed.

### One combined image for client and server

* Good, because there is one image to build and run.
* Bad, because the client and server need different ports and restart cycles (inferred as the
  reason for not choosing it; the repository has two Dockerfiles).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`MERN_Boilerplate/docker-compose.yml`, `MERN_Boilerplate/server/Dockerfile`,
`MERN_Boilerplate/client/Dockerfile`, `README.md` (Docker Setup), commit `5fe310f` (2026-05-26).
The original reasoning was not recorded; points marked (inferred) are reconstructed.
