# C4 Level 1: System Context, MERN Boilerplate

This diagram shows the system as one box, the people who use it and the developer who runs it.
It is for everyone. The project calls no third-party service, so there are no external systems.

```mermaid
flowchart TB
    user(["<b>End User</b><br/>[Person]<br/>Registers, logs in and reads their own profile"])
    dev(["<b>Developer</b><br/>[Person]<br/>Clones the project and runs it locally"])
    system["<b>MERN Boilerplate</b><br/>[Software System]<br/>Starter web app with user accounts and JWT login"]

    user -->|"Uses in a browser<br/>[HTTP]"| system
    dev -->|"Starts with Docker Compose or npm<br/>[shell commands]"| system

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    class user,dev c4person
    class system c4system
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End User | Person | Web browser | Registers, logs in, logs out and reads their own profile |
| Developer | Person | Docker Compose or npm | Clones the project and runs or extends the stack |
| MERN Boilerplate | Software system | React, Express, MongoDB | Provides register, login, logout and current-user features |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End User | MERN Boilerplate | Uses the client pages and the auth API | HTTP (JSON, cookies) |
| Developer | MERN Boilerplate | Starts the stack locally | Docker Compose, npm scripts |

Not applicable: no external system is called by the code. There is no email, payment, storage
or analytics integration (see [arc42 §3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `README.md`, `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/docker-compose.yml`
