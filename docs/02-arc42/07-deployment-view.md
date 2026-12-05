# 7. Deployment view

This section says where the system runs and how to start it. The diagram is in
[C4 Deployment](../03-c4-model/05-deployment.md).

## Option A: run without Docker

Requires Node.js 20 or later and a MongoDB instance (a local install or a container).

1. Run `npm install` in `MERN_Boilerplate/server` and in `MERN_Boilerplate/client`.
2. Start the server with `npm run dev` in `MERN_Boilerplate/server`. It runs nodemon on
   `MERN_Boilerplate/server/index.js`.
3. Start the client with `npm run dev` in `MERN_Boilerplate/client`. It runs the Vite dev server.

The server script `npm start` runs the same entry file with `node`, without nodemon.

## Option B: Docker Compose

The Compose file is `MERN_Boilerplate/docker-compose.yml`. Run it from `MERN_Boilerplate/`.

| Service | Build or image | Ports | Env file | Notes |
|---------|----------------|-------|----------|-------|
| `mongo` | `mongo:7` | 27017 on host | none | Named volume `mongo_data` for the MongoDB data folder |
| `server` | Built from `MERN_Boilerplate/server/Dockerfile` | 5050 on host, 5000 in container | server env file (git-ignored, not in the repository) | Depends on `mongo`. Source is bind-mounted |
| `client` | Built from `MERN_Boilerplate/client/Dockerfile` | 5173 | client env file (git-ignored, not in the repository) | Source is bind-mounted. Runs Vite with `--host` |

Both Dockerfiles use `node:20-alpine`, run `npm install` and start a development server with
`CMD`. Neither image builds a production bundle. Both env files must exist before
`docker compose up`, and both are ignored by git.

Commands:

- `docker compose up --build` starts all services.
- `docker compose down` stops them.
- `docker compose down -v` also deletes the `mongo_data` volume.

## Configuration

Names only. Values are set in local env files and are not stored here.

| Environment variable | File | Purpose | Required |
|----------------------|------|---------|----------|
| `PORT` | server env | Port the server listens on (defaults to 5000 in code) | No |
| `MONGO_URI` | server env | MongoDB connection string | Yes |
| `JWT_SECRET` | server env | Key used to sign and verify the JWT | Yes (not checked at start-up) |
| `JWT_EXPIRES_IN` | server env | Lifetime of the JWT | Yes (not checked at start-up) |
| `CLIENT_URL` | server env | The only origin allowed by CORS | Yes (not checked at start-up) |
| `NODE_ENV` | server env | Sets the cookie `secure` flag when equal to `production` | No |
| `VITE_API_URL` | client env | Base URL for the Axios instance; read when the dev server starts | Yes |

## Hosting

Not applicable: the repository has no hosting configuration. There is no Vercel config file, no
cloud template and no Kubernetes file. The README's "Production Nginx reverse proxy" item is
planned and not built.

## Build and CI

- The client `build` script runs `vite build`. Nothing in the repository runs it automatically.
- No CI workflow exists. There is no `.github/workflows` folder.
- The README lists `npm run lint:fix` and `npm run format` scripts. The client `package.json`
  does not define them; only `dev`, `build`, `lint` and `preview` exist.

**Evidence:** `MERN_Boilerplate/docker-compose.yml`, `MERN_Boilerplate/server/Dockerfile`,
`MERN_Boilerplate/client/Dockerfile`, `MERN_Boilerplate/server/package.json`,
`MERN_Boilerplate/client/package.json`, `README.md`, `.gitignore`
