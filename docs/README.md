# AIUB Notice Bot: documentation index

Last updated: 2026-12-05

The bot checks the AIUB notices page, finds notices it has not seen, and sends
each new one as a Telegram message. The code is in `src/`. The schedule is in
`.github/workflows/check-notices.yml`.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, 12 sections, one file each |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs), plus an index and a blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirement, design, code, tests, status |

## Docs as code

These rules apply to every change in this repository:

- Docs live in the repo, next to the code. They are Markdown files with Mermaid diagrams.
- A change that alters the behaviour or structure described here updates the docs in the same pull request as the code.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new one and mark the old one as superseded.
- Every new requirement gets a row in the RTM.
- The docs describe what the code does now. When code and docs disagree, fix the docs or the code in the same change.
