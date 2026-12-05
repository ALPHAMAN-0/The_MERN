# MERN Boilerplate: documentation

The MERN Boilerplate is a full-stack starter in `MERN_Boilerplate/`: a React client (Vite), an
Express 5 API and MongoDB, with JWT login in an httpOnly cookie and Docker Compose. The API
provides register, login, logout and the current user.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files were already in the repository. This run did not change them.

- [README.md](../README.md): the project overview and setup steps.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an architecture note in the repository root.
- [CLAUDE.md](../CLAUDE.md) and [Instruction.md](../Instruction.md): project notes in the repository root.
- Short notes in the root, one per area: [Client.md](../Client.md), [Config.md](../Config.md),
  [Controllers.md](../Controllers.md), [Database.md](../Database.md), [Middleware.md](../Middleware.md),
  [Models.md](../Models.md), [Routes.md](../Routes.md), [Server.md](../Server.md), [Utils.md](../Utils.md).
- [Plan/Plan.png](../Plan/Plan.png): a planning image.
- [MERN_Boilerplate/client/README.md](../MERN_Boilerplate/client/README.md): the client folder's README.
- [MERN_Boilerplate/docs/README.md](../MERN_Boilerplate/docs/README.md): a placeholder that asks for an
  architecture image. The image is not in the repository.

## Docs as code

- Docs live in this repository next to the code. They are Markdown files, and diagrams use Mermaid.
- A change to the code that changes its behaviour or structure is made in the same commit (or pull
  request) as the matching docs change.
- A new architectural decision gets a new ADR in `docs/04-adr/`. An accepted ADR is never rewritten.
  To change a decision, write a new ADR and mark the old one as superseded.
- Every new requirement gets a row in the traceability matrix, with its design, implementation,
  verification and status.
- Links between docs files are relative.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `3e0c31d` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. |
