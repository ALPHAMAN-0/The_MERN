# 3. Context and scope

This section sets the system boundary: who uses the system, and what it talks to. The diagram is
in [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Actor | What it sends to the system | What it gets back |
|-------|-----------------------------|-------------------|
| End User (in a browser) | Name, email and password at register; email and password at login; the session cookie on later requests | A user summary (id, name, email) and the session cookie; the current user for `GET /api/auth/me` |
| Developer | The repository, and the env variables for the server and client | A running stack with Docker Compose, or the two dev servers with npm |

The code calls no third-party service. There is no email, payment, storage or analytics
integration.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to Client Web App | HTTP, HTML and JavaScript | The Vite dev server, port 5173 in Compose |
| Client Web App to API Server | JSON over HTTP, with cookies | URL in `VITE_API_URL`; in Compose the host port is 5050 |
| API Server to MongoDB | MongoDB wire protocol, through Mongoose | Connection string in `MONGO_URI` |
| Browser to API Server (cookie) | `token` cookie, httpOnly, sameSite strict | Set by `POST /api/auth/register` and `POST /api/auth/login` |

Endpoints and connection strings come from environment variables (`VITE_API_URL`, `MONGO_URI`,
`CLIENT_URL`). No values are stored in these docs.

The API accepts cross-origin requests only from the origin in `CLIENT_URL`, with credentials.

## Scope

**In scope:** the auth API, the user model, the client auth plumbing (context, Axios instance, route
guard), the Docker Compose stack and the client lint setup.

**Out of scope:** the features listed as planned in the README: refresh tokens, roles, email
verification, password reset, rate limiting, CI/CD, an Nginx reverse proxy and Swagger. They are
tracked as not implemented in the [traceability matrix](../05-rtm/README.md).

**Evidence:** `MERN_Boilerplate/server/index.js`, `MERN_Boilerplate/client/src/api/axios.js`,
`MERN_Boilerplate/server/config/db.js`, `MERN_Boilerplate/docker-compose.yml`, `README.md`
