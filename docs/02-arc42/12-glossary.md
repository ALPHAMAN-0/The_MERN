# 12. Glossary

Terms as used in this repository and in these docs. Sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record. See the [ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| AuthContext | React context that holds the current user. See `MERN_Boilerplate/client/src/context/AuthContext.jsx`. |
| Axios | HTTP client used by the client app. |
| bcrypt | Slow hash function for passwords, used through bcryptjs. |
| Bind mount | Host folder mounted into a container, so edits show without a rebuild. |
| C4 | Four-level model of diagrams (context, container, component, code). See the [C4 model](../03-c4-model/README.md). |
| CORS | Browser rule for requests across origins. The server allows one origin. |
| Docker Compose | Tool that starts several containers from one file. |
| ESM | ES modules. Both package files set the module type to module. |
| Express | Node.js web framework used for the API. |
| FR and NFR | Functional and non-functional requirement IDs used in the [RTM](../05-rtm/README.md). |
| httpOnly cookie | A cookie that JavaScript in the browser cannot read. |
| HMR | Hot module replacement. Updates the page when code changes. |
| JWT | JSON Web Token. Signed with `JWT_SECRET` and carries the user id. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| MERN | MongoDB, Express, React and Node.js. |
| Mongoose | Object data modelling library for MongoDB. |
| Named volume | Docker-managed storage. Here `mongo_data`. |
| ODM | Object data modeller. Mongoose is one. |
| Prettier | Code formatter. |
| Protect middleware | Express middleware that checks the JWT. See `MERN_Boilerplate/server/middleware/auth.middleware.js`. |
| Protected route | React component that redirects when there is no user. See `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx`. |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md). |
| sameSite strict | Cookie setting that stops the browser from sending the cookie on cross-site requests. |
| Vite | Build tool and dev server for the client. Uses HMR. |
| VITE_ prefix | Prefix that makes a client environment variable readable through `import.meta.env`. |
