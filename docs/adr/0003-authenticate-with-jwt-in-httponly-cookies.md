# ADR-0003: Keep the login session in a signed JWT inside an httpOnly cookie

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows when this was chosen.

## Context
The React client and the Express server run on different origins in development (ports 5173 and 5050 or 5000). The client must send credentials on every API call. The README says the token is kept in an httpOnly cookie "not localStorage", to protect against XSS. The server issues the token in `MERN_Boilerplate/server/utils/generateToken.js`.

## Decision
We sign a JWT with `JWT_SECRET` and send it as a cookie named `token`. The cookie is `httpOnly`, `sameSite: strict`, and `secure` only when `NODE_ENV` is `production`. The server reads the cookie in `MERN_Boilerplate/server/middleware/auth.middleware.js`. The client sends it with `withCredentials: true`.

## Alternatives Considered
### Alternative 1: JWT in localStorage with an Authorization header
- **Pros**: Works across origins without cookie settings. Common in tutorials.
- **Cons**: JavaScript can read the token, so XSS can steal it.
- **Why not**: The README states the cookie choice was made to avoid this risk.

### Alternative 2: Server-side sessions with a session store
- **Pros**: The server can revoke a session at once.
- **Cons**: Needs a session store, which the repository does not have.
- **Why not**: (inferred) No session library is in `MERN_Boilerplate/server/package.json`.

## Consequences
### Positive
- JavaScript on the page cannot read the token.
- The client code stays small. The browser sends the cookie.

### Negative
- The server cannot revoke a token before it expires. Logout only clears the cookie.
- The cookie lifetime is fixed at 7 days, while the JWT lifetime comes from `JWT_EXPIRES_IN`. The two can differ.
- `sameSite: strict` limits cross-site use of the cookie.

### Risks
- Refresh token rotation is planned in the README but is not in the code.
