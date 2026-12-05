# ADR-0004: Organise the Express API in routes, controllers, middleware and models

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows when this was chosen.

## Context
The server is a small Express 5 app. The code is meant to teach and to be extended. The root note `ARCHITECTURE.md` and the README both describe one folder per layer. Each file holds one concern, for example the auth routes file or the user model file.

## Decision
We split the server into folders by layer: config, routes, controllers, middleware, models and utils. Routes map URLs to controller functions. Middleware runs before controllers. Controllers use models and utilities. Each new resource gets its own model, controller and route file, mounted under /api and the resource name in `MERN_Boilerplate/server/index.js`.

## Alternatives Considered
### Alternative 1: One file for the whole server
- **Pros**: Fewest files. Easy to read in one screen.
- **Cons**: Hard to extend once there is more than one resource.
- **Why not**: (inferred) The boilerplate is meant to grow into full apps, as the README's project ideas show.

### Alternative 2: Feature folders, one folder per resource
- **Pros**: All code for one feature sits together.
- **Cons**: Less clear for a first-time reader who expects one folder per layer.
- **Why not**: (inferred) The repository uses layer folders. No feature folders exist.

## Consequences
### Positive
- Each file has one job and a predictable name, for example the auth controller file.
- Adding a resource follows the same steps as the auth resource.

### Negative
- A small feature touches several folders.
- Controllers have no try and catch blocks, and there is no shared error handler. See [§8](../architecture/08-crosscutting-concepts.md).

### Risks
- Without tests, a change in one layer can break another without notice.
