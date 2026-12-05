# 8. Crosscutting concepts

## Authentication
- Login and register issue a JWT. The payload is `{ id }` (see `MERN_Boilerplate/server/utils/generateToken.js`).
- The token is signed with `JWT_SECRET`. The lifetime comes from `JWT_EXPIRES_IN`.
- The token is set as the `token` cookie with `httpOnly`, `sameSite: strict`, `maxAge` of 7 days and `secure` in production.
- `MERN_Boilerplate/server/middleware/auth.middleware.js` reads the cookie, verifies the JWT and loads the user without the password field into `req.user`.
- Logout clears the cookie. There is no server-side revocation. See [ADR-0003](../adr/0003-authenticate-with-jwt-in-httponly-cookies.md).

## Authorization
Only one check exists: a valid token is required for the current-user route (GET on /api/auth/me). There are no roles and no per-resource rules. Role-based access control is planned in the README.

## Passwords
- `MERN_Boilerplate/server/models/user.model.js` hashes the password with bcryptjs and cost 10 in a `pre('save')` hook. The hash runs only when the password field changed.
- `matchPassword` compares the plain password with the stored hash.

## Validation
- Mongoose checks only that `name`, `email` and `password` are present. A unique index on `email` is declared in the schema.
- Request bodies are not checked for type, length or format. The controllers read `req.body` directly.
- No validation library is in `MERN_Boilerplate/server/package.json`.

## Error handling
- Controllers return explicit responses for known cases: 400 for a duplicate email, 401 for bad credentials or a missing or invalid token.
- Controllers have no try and catch blocks, and the app has no error-handling middleware. Unhandled errors go to the default Express 5 handler. (inferred from Express 5 behaviour)
- `MERN_Boilerplate/server/config/db.js` logs the error message and exits the process if the database connection fails.

## Logging
- `console.log` and `console.error` only. No logging library is used.
- The server logs `Server running on port` at start. The message prints `process.env.PORT`, which is `undefined` when the default port is used.

## Persistence
- Mongoose models with `timestamps: true`, which adds `createdAt` and `updatedAt`.
- The Compose stack stores data in the `mongo_data` volume.

## Configuration
- `dotenv.config()` runs in `MERN_Boilerplate/server/index.js`.
- Client variables use the `VITE_` prefix and are read through `import.meta.env` in `MERN_Boilerplate/client/src/api/axios.js`.

## CORS and cookies
- CORS allows only `CLIENT_URL` and sends credentials. See `MERN_Boilerplate/server/index.js`.
- The client sets `withCredentials: true` on every request.

## Code style
- ESLint flat config in `MERN_Boilerplate/client/eslint.config.js` with React Hooks and React Refresh rules.
- Prettier settings in `MERN_Boilerplate/client/.prettierrc`.
- The server has no linter or formatter configuration.

## Internationalisation and UI theming
Not applicable: no translation files, locale code or theme system exists in the repository.
