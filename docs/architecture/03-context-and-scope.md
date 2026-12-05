# 3. Context and scope

## Business context
- **Users** open the React client in a browser to register, log in and log out.
- **Developers** clone the repository and use it as a starting point for their own MERN apps.

The code does not call any third-party service. There is no email, payment, storage or analytics integration.

## Technical context
| Partner | Channel | Data exchanged |
|---------|---------|----------------|
| Browser | HTTP | Loads the client pages |
| Client app (React, Vite) | HTTP JSON to the API, with cookies | Credentials, user summary, session cookie |
| Server API (Express) | MongoDB wire protocol through Mongoose | User documents |
| MongoDB | Connection string from `MONGO_URI` | Users |

The client sends requests to the URL in `VITE_API_URL`. The server accepts requests from the origin in `CLIENT_URL` only.

```mermaid
flowchart LR
  User["User in browser"] -->|"HTTP"| Client["Client app React and Vite"]
  Client -->|"JSON API with cookies"| Server["Server API Express"]
  Server -->|"Mongoose"| Mongo["MongoDB"]
```

## Scope
In scope: the auth API, the user model, the client auth plumbing, the Docker Compose stack and the lint setup.

Out of scope: the planned features in the README (refresh tokens, roles, email verification, password reset, Nginx, Swagger). They are tracked in [the traceability matrix](../requirements/traceability-matrix.md).
