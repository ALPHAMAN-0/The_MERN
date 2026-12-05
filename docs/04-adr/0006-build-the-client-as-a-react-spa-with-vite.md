---
status: accepted
date: 2026-05-26
decision-makers: project maintainers
---

# Build the client as a React single-page app with Vite

## Context and Problem Statement

The client has to show login and register screens and call the JSON API with cookies. The API
is a separate Express server, so the client does not need to render pages on the server. Which
frontend approach and build tool should the client use?

## Decision Drivers

* A fast development server with hot module replacement
* A small setup that learners can read
* A client that talks to a separate API over HTTP

## Considered Options

* React single-page app built with Vite
* Next.js with server-side rendering (inferred)
* Pages rendered by the Express server (inferred)

## Decision Outcome

Chosen option: "React single-page app built with Vite", because the client is a separate app
that calls the API over HTTP, and the README names React 19 and Vite as the frontend stack.

### Consequences

* Good, because `npm run dev` starts the Vite dev server with hot module replacement.
* Good, because `npm run build` (`vite build`) produces static files for hosting.
* Bad, because the client is mostly the Vite starter page today. The router, `AuthProvider` and
  `ProtectedRoute` are not mounted, and the login and register screens do not exist (see
  [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-04).
* Bad, because no container serves the built files. Both Dockerfiles run the dev server.

### Confirmation

`MERN_Boilerplate/client/package.json` lists `react`, `react-dom`, `vite` and
`@vitejs/plugin-react`, and its scripts are `dev`, `build` and `preview`.
`MERN_Boilerplate/client/src/main.jsx` renders the React tree with `createRoot`.

## Pros and Cons of the Options

### React single-page app built with Vite

* Good, because the build tool is small and the dev server starts quickly.
* Bad, because routing and server rendering are not included; they must be added by hand.

### Next.js with server-side rendering (inferred)

* Good, because it renders pages on the server and includes routing.
* Bad, because it would add a second server runtime next to the Express API (inferred).

### Pages rendered by the Express server (inferred)

* Good, because there would be one server and no client build.
* Bad, because the README's stack and the learning goal are React-based.

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `MERN_Boilerplate/client/package.json`,
`MERN_Boilerplate/client/vite.config.js`, `MERN_Boilerplate/client/src/main.jsx`,
`MERN_Boilerplate/client/Dockerfile`, commit `5fe310f` (2026-05-26). The file
`MERN_Boilerplate/client/vite.config.js` changed on 2026-10-31 (commit `2f62032`) to remove
code that did not belong to the project; the current file contains only the React plugin. The
original reasoning was not recorded; points marked (inferred) are reconstructed.
