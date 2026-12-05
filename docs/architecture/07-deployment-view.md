# 7. Deployment view

## Option A: Run without Docker
Requires Node.js 20 or later and a MongoDB instance (local install or a container).

1. Run `npm install` in `MERN_Boilerplate/server` and in `MERN_Boilerplate/client`.
2. Start the server with `npm run dev` in `MERN_Boilerplate/server`. It uses nodemon and runs the server entry file `MERN_Boilerplate/server/index.js`.
3. Start the client with `npm run dev` in `MERN_Boilerplate/client`. It runs the Vite dev server.

The server script `npm start` runs the same entry file with node, without nodemon.

## Option B: Docker Compose
The Compose file is `MERN_Boilerplate/docker-compose.yml`. Run it from `MERN_Boilerplate/`.

```mermaid
flowchart LR
  Host["Host machine"] -->|"port 5173"| Client["client container Vite dev server"]
  Host -->|"port 5050"| Server["server container Express on 5000"]
  Host -->|"port 27017"| Mongo["mongo container mongo 7"]
  Client -->|"HTTP to VITE_API_URL"| Server
  Server -->|"MONGO_URI"| Mongo
  Mongo --- Vol[("mongo_data volume")]
```

| Service | Build or image | Ports | Env file | Notes |
|---------|----------------|-------|----------|-------|
| `mongo` | `mongo:7` | 27017 on host | none | Named volume `mongo_data` for the MongoDB data folder in the container |
| `server` | Built from `MERN_Boilerplate/server/Dockerfile` | 5050 on host, 5000 in container | Server env file | Depends on `mongo`. Source is bind-mounted. |
| `client` | Built from `MERN_Boilerplate/client/Dockerfile` | 5173 | Client env file | Source is bind-mounted. Runs Vite with `--host`. |

Both Dockerfiles use `node:20-alpine`, run `npm install` and start the dev server with `CMD`. Neither image builds a production bundle. The Compose file names an env file for the server and one for the client, so both must exist before `docker compose up`. Those files are git-ignored.

Commands from the README:
- `docker compose up --build` starts all services.
- `docker compose down` stops them.
- `docker compose down -v` also deletes the `mongo_data` volume.

## Configuration

Names only. Values are set in local env files and are not stored here.

| File | Variable | Used for |
|------|----------|----------|
| Server env file | `PORT` | Port the server listens on (defaults to 5000 in code) |
| Server env file | `MONGO_URI` | MongoDB connection string |
| Server env file | `JWT_SECRET` | Key used to sign and verify the JWT |
| Server env file | `JWT_EXPIRES_IN` | Lifetime of the JWT |
| Server env file | `CLIENT_URL` | Only origin allowed by CORS |
| Server env file | `NODE_ENV` | Sets the cookie `secure` flag when equal to `production` |
| Client env file | `VITE_API_URL` | Base URL for the Axios instance. Read at build or dev-server start. |

## Hosting
Not applicable: the repository has no hosting configuration. There is no Vercel config file, no cloud template and no Kubernetes file. The README's "Production Nginx reverse proxy" item is planned and not built.

## Build and CI
- The client `build` script runs `vite build`. Nothing in the repository runs it automatically.
- No CI workflow exists. There is no GitHub workflow folder.
