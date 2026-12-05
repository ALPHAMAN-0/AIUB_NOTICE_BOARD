# AIUB Notice Bot: documentation

The AIUB Notice Bot checks the AIUB notices page, finds notices it has not seen, and sends each new
one as a Telegram message. It is a Python 3.12 script that runs four times a day on GitHub Actions.
The code is in `src/`. The schedule is in `.github/workflows/check-notices.yml`.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code, test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. They were written before this documentation set and are not
maintained by it:

- [README.md](../README.md): the project's own readme, with setup steps.
- [ARCHITECTURE.md](../ARCHITECTURE.md): the project's own architecture notes.
- [CLAUDE.md](../CLAUDE.md), `Instruction.md` and the short component notes at the repo root (`Main.md`, `Classifier.md`, `Notifier.md`, `Scraper.md`, `State.md`, `GitHubActionsWorkflow.md`): working notes for tools and contributors.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `5d9c48e` | Whole repository: migrated from the 2026-12-05 layout to the five pillars; ADR-0007 added |
