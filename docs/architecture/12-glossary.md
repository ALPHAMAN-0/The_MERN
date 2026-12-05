# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| MERN | MongoDB, Express, React and Node.js |
| arc42 | The architecture documentation template used in `docs/architecture/` |
| ADR | Architecture decision record. See [docs/adr](../adr/README.md). |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
| FR and NFR | Functional and non-functional requirement IDs used in the matrix |
| JWT | JSON Web Token. Signed with `JWT_SECRET` and carries the user id. |
| httpOnly cookie | A cookie that JavaScript in the browser cannot read |
| sameSite strict | Cookie setting that stops the browser from sending the cookie on cross-site requests |
| bcrypt | Slow hash function for passwords, used through bcryptjs |
| Mongoose | Object data modelling library for MongoDB |
| ODM | Object data modeller. Mongoose is one. |
| Express | Node.js web framework used for the API |
| CORS | Browser rule for requests across origins. The server allows one origin. |
| Axios | HTTP client used by the client app |
| Vite | Build tool and dev server for the client. Uses HMR. |
| HMR | Hot module replacement. Updates the page when code changes. |
| ESM | ES modules. Both package files set the module type to module. |
| ESLint flat config | ESLint configuration file format used by the client |
| Prettier | Code formatter |
| Docker Compose | Tool that starts several containers from one file |
| Bind mount | Host folder mounted into a container, so edits show up without a rebuild |
| Named volume | Docker-managed storage. Here `mongo_data`. |
| AuthContext | React context that holds the current user. See `MERN_Boilerplate/client/src/context/AuthContext.jsx`. |
| Protected route | React component that redirects when there is no user. See `MERN_Boilerplate/client/src/routes/ProtectedRoute.jsx`. |
| Protect middleware | Express middleware that checks the JWT. See `MERN_Boilerplate/server/middleware/auth.middleware.js`. |
