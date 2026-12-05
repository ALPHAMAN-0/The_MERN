# Documentation index: The_MERN

Docs for the MERN boilerplate in `MERN_Boilerplate/`. Written from the code on 2026-12-05.

## Folders
| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture, sections 1 to 12 |
| [adr/](adr/README.md) | Architecture decision records and the template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix |

## Other notes in the repository
These files were already in the repository. They were not changed.
- [ARCHITECTURE.md](../ARCHITECTURE.md) and [CLAUDE.md](../CLAUDE.md) in the repository root.
- [README.md](../README.md) in the repository root: the project overview and setup steps.
- [MERN_Boilerplate/docs/README.md](../MERN_Boilerplate/docs/README.md): placeholder for an architecture image.

## Docs as code
- Docs live in this repository next to the code. They are Markdown files, and diagrams use Mermaid.
- A change to the code that changes its behaviour or structure is made in the same pull request as the matching docs change.
- A new architectural decision gets a new ADR in `docs/adr/`. An accepted ADR is never rewritten. To change a decision, write a new ADR and mark the old one as superseded.
- Every new requirement gets a row in the traceability matrix, with its design, implementation, verification and status.
- Links between docs files are relative.
