---
status: accepted
date: 2026-05-26
decision-makers: project maintainers
---

# Organise the Express API in routes, controllers, middleware and models

## Context and Problem Statement

The server is a small Express 5 app, meant to teach and to be extended. Each file should hold
one concern, for example the auth routes or the user model. How should the server code be
split into files and folders?

## Decision Drivers

* Each file has one job and a predictable name
* A new resource can be added by repeating the steps of the first one
* A first-time reader can find code by its role

## Considered Options

* Folders by layer: config, routes, controllers, middleware, models, utils
* One file for the whole server
* Feature folders, one folder per resource

## Decision Outcome

Chosen option: "Folders by layer", because each file has one role, the role is in the folder
name, and the root note `ARCHITECTURE.md` and the README both describe one folder per layer.

### Consequences

* Good, because each file has one job and a predictable name, for example the auth controller
  file.
* Good, because adding a resource follows the same steps as the auth resource.
* Bad, because a small feature touches several folders.
* Bad, because controllers have no try and catch blocks, and there is no shared error handler
  (see [arc42 §8](../02-arc42/08-crosscutting-concepts.md)).
* Risk: without tests, a change in one layer can break another without notice.

### Confirmation

`MERN_Boilerplate/server/index.js` mounts each resource's routes under `/api` and the resource
name. The folders `config`, `routes`, `controllers`, `middleware`, `models` and `utils` exist
under `MERN_Boilerplate/server/`. A new resource with its own folder would go against this
decision.

## Pros and Cons of the Options

### One file for the whole server

* Good, because it has the fewest files and fits on one screen.
* Bad, because it is hard to extend once there is more than one resource (inferred as the
  reason for not choosing it; the boilerplate is meant to grow, as the README's project ideas
  show).

### Feature folders, one folder per resource

* Good, because all code for one feature sits together.
* Bad, because it is less clear for a first-time reader who expects one folder per layer
  (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/server/routes/auth.routes.js`,
`MERN_Boilerplate/server/controllers/auth.controller.js`, `ARCHITECTURE.md`, commit `5fe310f`
(2026-05-26). The original reasoning was not recorded; points marked (inferred) are
reconstructed.
