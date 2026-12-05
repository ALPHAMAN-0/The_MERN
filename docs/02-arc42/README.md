# 2. arc42: architecture of the MERN Boilerplate

The MERN Boilerplate is a full-stack starter. It has a React client (Vite), an Express 5 API
and a MongoDB database, all in `MERN_Boilerplate/`. The API provides register, login, logout
and a current-user endpoint, with a signed JWT in an httpOnly cookie. Diagrams are in
[C4 model](../03-c4-model/README.md). Decisions are in [ADR index](../04-adr/README.md).
Requirements are in the [RTM](../05-rtm/README.md).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the starter does, its key features, its quality goals and who uses it |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Runtime and framework versions, the cross-origin cookie setup, npm and conventions |
| 3 | [Context and scope](03-context-and-scope.md) | The browser, the client, the API and MongoDB; no external services |
| 4 | [Solution strategy](04-solution-strategy.md) | The technology choices and where each one is decided |
| 5 | [Building block view](05-building-block-view.md) | The client and server blocks, their files, and what is not wired yet |
| 6 | [Runtime view](06-runtime-view.md) | Register, login and current-user flows, and logout |
| 7 | [Deployment view](07-deployment-view.md) | Docker Compose with three services, or a run without Docker |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, passwords, validation, errors, logging, configuration, CORS |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The ADR list with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios with the evidence for each |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known gaps, ordered by priority |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read §1 (goals), §3 (context), §4 (strategy) and §5 (building
blocks), then the [C4 Level 2 container diagram](../03-c4-model/02-container.md).
