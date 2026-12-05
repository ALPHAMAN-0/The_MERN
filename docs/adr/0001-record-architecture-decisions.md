# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context
The repository holds a MERN starter app (`MERN_Boilerplate/`) with several structural choices: a Node.js API, a React client, MongoDB storage, cookie-based login and Docker Compose. Those choices are visible in code, but the reasons behind them are not written down. Future changes need a place to record why a choice was made.

## Decision
We record architecture decisions as short Markdown files in `docs/adr/`. Each file uses the Nygard format from adr.github.io, with a number, a title, a status and a date. Accepted records are not rewritten. A later decision supersedes an earlier one by a new record.

## Alternatives Considered
### Alternative 1: Keep decisions only in the README
- **Pros**: One file to read. No extra folder.
- **Cons**: The README mixes setup steps, features and plans. Old reasons get lost when the README changes.
- **Why not**: (inferred) The README already covers setup and features, so decisions need their own place.

### Alternative 2: Use a wiki or an external tool
- **Pros**: Easy to edit in a browser.
- **Cons**: Lives outside the repository, so it is not reviewed with the code and can drift.
- **Why not**: (inferred) The project keeps its docs in the repository.

## Consequences
### Positive
- Decisions are reviewed in the same pull request as the code they describe.
- New contributors can find the reasons for the main choices.

### Negative
- Each new decision needs a short written record.

### Risks
- Records can fall out of date if nobody adds a new record when a choice changes.
