---
status: accepted
date: 2026-05-26
decision-makers: project maintainers
---

# Keep the login session in a signed JWT inside an httpOnly cookie

## Context and Problem Statement

The React client and the Express server run on different origins in development (ports 5173
and 5000, or 5050 through Docker). The client must send credentials on every API call. The
README says the token is kept in an httpOnly cookie, not in localStorage, to protect against
XSS. How should the server issue and carry the login session?

## Decision Drivers

* JavaScript on the page must not be able to read the session token
* The browser should send the token without client code handling it
* No extra service (such as a session store) should be needed

## Considered Options

* Signed JWT in an httpOnly cookie
* JWT in localStorage with an Authorization header
* Server-side sessions with a session store

## Decision Outcome

Chosen option: "Signed JWT in an httpOnly cookie", because page scripts cannot read an httpOnly
cookie, the browser sends it on each request when the client uses `withCredentials: true`, and
no session store is needed.

### Consequences

* Good, because JavaScript on the page cannot read the token.
* Good, because the client code stays small; the browser sends the cookie.
* Bad, because the server cannot revoke a token before it expires. Logout only clears the
  cookie.
* Bad, because the cookie lifetime is fixed at 7 days, while the JWT lifetime comes from
  `JWT_EXPIRES_IN`. The two can differ.
* Bad, because `sameSite: strict` limits cross-site use of the cookie.
* Risk: refresh token rotation is listed as planned in the README but is not in the code.

### Confirmation

`MERN_Boilerplate/server/utils/generateToken.js` sets the `token` cookie with `httpOnly`,
`sameSite: strict` and `secure` in production. `MERN_Boilerplate/server/middleware/auth.middleware.js`
reads it. `MERN_Boilerplate/client/src/api/axios.js` sets `withCredentials: true`. A review
should keep these three settings in place.

## Pros and Cons of the Options

### JWT in localStorage with an Authorization header

* Good, because it works across origins without cookie settings, and many tutorials use it.
* Bad, because JavaScript can read the token, so XSS can steal it.

### Server-side sessions with a session store

* Good, because the server can revoke a session at once.
* Bad, because it needs a session store, which the repository does not have.
* Bad, because no session library is in `MERN_Boilerplate/server/package.json` (inferred as
  the reason for not choosing it).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`MERN_Boilerplate/server/utils/generateToken.js`, `MERN_Boilerplate/server/middleware/auth.middleware.js`,
`MERN_Boilerplate/client/src/api/axios.js`, `README.md` (Features), commit `5fe310f` (2026-05-26).
The original reasoning was not recorded; points marked (inferred) are reconstructed.
