# 6. Runtime view

This section traces the three auth flows through the code, plus logout and the client start-up.
Each scenario uses the participant names of [C4 Level 2](../03-c4-model/02-container.md) and
[C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: Register

A new visitor creates an account. The response sets the session cookie.

```mermaid
sequenceDiagram
  participant B as End User browser
  participant R as Auth Routes
  participant C as Auth Controller
  participant M as User Model
  participant D as MongoDB
  B->>R: POST /api/auth/register
  R->>C: register
  C->>M: findOne by email
  M->>D: query users
  D-->>M: user or none
  alt email already exists
    C-->>B: 400 User already exists
  else new email
    C->>M: create user
    M->>M: pre save bcrypt hash
    M->>D: insert user
    C->>C: sign JWT and set token cookie
    C-->>B: 201 with id, name and email
  end
```

Notable points:

- The duplicate check uses `findOne` on the email, then the unique index on `email` is the
  second guard (`MERN_Boilerplate/server/models/user.model.js`).
- The password is hashed in the `pre('save')` hook, not in the controller.
- The request body is read directly (`req.body`), with no validation (see [§8](08-crosscutting-concepts.md#validation)).

## Scenario 2: Log in

A user logs in with email and password. The response sets the session cookie.

```mermaid
sequenceDiagram
  participant B as End User browser
  participant C as Auth Controller
  participant M as User Model
  participant D as MongoDB
  B->>C: POST /api/auth/login with email and password
  C->>M: findOne by email
  M->>D: query users
  D-->>M: user or none
  alt no user or wrong password
    C-->>B: 401 Invalid credentials
  else password matches
    C->>C: sign JWT and set token cookie
    C-->>B: 200 with id, name and email
  end
```

The same 401 message is returned for an unknown email and for a wrong password
(`MERN_Boilerplate/server/controllers/auth.controller.js`). Registration does not hide this: its
duplicate-email message is explicit.

## Scenario 3: Read the current user

A logged-in user asks for their own record. The Protect Middleware runs first.

```mermaid
sequenceDiagram
  participant B as End User browser
  participant R as Auth Routes
  participant P as Protect Middleware
  participant C as Auth Controller
  participant D as MongoDB
  B->>R: GET /api/auth/me with token cookie
  R->>P: protect
  alt no token cookie
    P-->>B: 401 Not authorized
  else token present
    P->>P: verify JWT with JWT_SECRET
    alt verification fails
      P-->>B: 401 Token invalid
    else verified
      P->>D: find user by id without password
      D-->>P: user document
      P->>C: next
      C-->>B: 200 with user JSON
    end
  end
```

If the token is valid but the user was deleted, `req.user` is `null`. The controller then
returns `null` with status 200. This follows from the code and is not tested.

## Logout

The logout route clears the `token` cookie and returns `{ message: 'Logged out' }`. It does not
check the token, and the token stays valid on the server until it expires.

## Client start-up (not wired)

`AuthProvider` in `MERN_Boilerplate/client/src/context/AuthContext.jsx` would call
`/auth/me` once on mount. The provider is not rendered by `MERN_Boilerplate/client/src/main.jsx` or
`MERN_Boilerplate/client/src/App.jsx`, so this flow does not run in the current app.

**Evidence:** `MERN_Boilerplate/server/routes/auth.routes.js`, `MERN_Boilerplate/server/controllers/auth.controller.js`,
`MERN_Boilerplate/server/middleware/auth.middleware.js`, `MERN_Boilerplate/server/models/user.model.js`,
`MERN_Boilerplate/server/utils/generateToken.js`, `MERN_Boilerplate/client/src/context/AuthContext.jsx`
