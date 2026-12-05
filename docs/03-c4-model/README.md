# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows a software architecture as maps at different zoom
levels, like a map app. Each level answers a different question. These pages are the single
source of the diagrams; [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (client app, API, database) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the API Server and the Client Web App | Developers |
| 4 | [Code](04-code.md) | The user entity, only where it helps | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run on a developer machine | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow has a label: what it does, and the protocol where it matters.
3. Every diagram has a heading that says its level and scope.
4. Each diagram stays within about 15 to 20 elements.
5. The same name is used for the same thing on every page, in arc42, the ADRs and the RTM.
6. Only what exists in the code or configuration is drawn. The project calls no external
   service, so the diagrams show no external systems.

## Names used on every page

| Name | Kind | Where it is |
|------|------|-------------|
| End User | Person | Uses the app in a browser |
| Developer | Person | Clones the repository and runs the stack |
| MERN Boilerplate | Software system | The whole project |
| Client Web App | Container | `MERN_Boilerplate/client/` (React 19, Vite 8) |
| API Server | Container | `MERN_Boilerplate/server/` (Express 5 on Node.js 20) |
| MongoDB | Container (data store) | Compose service `mongo` (MongoDB 7, Mongoose 9 in the API) |
