# 6. Runtime view

Three scenarios cover the whole auth API. Each one is traced through the code in `MERN_Boilerplate/server/`.

## Scenario 1: Register

```mermaid
sequenceDiagram
  participant B as Browser
  participant R as Express route
  participant C as Register controller
  participant M as User model
  participant D as MongoDB
  B->>R: POST api auth register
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
    C-->>B: 201 with id name and email
  end
```

## Scenario 2: Log in

```mermaid
sequenceDiagram
  participant B as Browser
  participant C as Login controller
  participant M as User model
  participant D as MongoDB
  B->>C: POST api auth login with email and password
  C->>M: findOne by email
  M->>D: query users
  D-->>M: user or none
  alt no user or wrong password
    C-->>B: 401 Invalid credentials
  else password matches
    C->>C: sign JWT and set token cookie
    C-->>B: 200 with id name and email
  end
```

The same 401 message is used for an unknown email and a wrong password. This is observed in `MERN_Boilerplate/server/controllers/auth.controller.js`.

## Scenario 3: Read the current user

```mermaid
sequenceDiagram
  participant B as Browser
  participant R as Express route
  participant P as Protect middleware
  participant C as getMe controller
  participant D as MongoDB
  B->>R: GET api auth me with token cookie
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

If the token is valid but the user was deleted, `req.user` is `null`. `getMe` then returns `null` with status 200. This is observed in the code, not tested.

## Logout
The logout route clears the `token` cookie and returns `{ message: 'Logged out' }`. It does not check the token. The token stays valid on the server until it expires.

## Client start-up (not wired)
`AuthProvider` in `MERN_Boilerplate/client/src/context/AuthContext.jsx` calls the current-user route once on mount. The provider is not rendered by `MERN_Boilerplate/client/src/main.jsx` or `MERN_Boilerplate/client/src/App.jsx`, so this flow does not run in the current app.
