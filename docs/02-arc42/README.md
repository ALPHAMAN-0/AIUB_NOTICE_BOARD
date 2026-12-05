# arc42: architecture of the AIUB Notice Bot

The AIUB Notice Bot is a small Python 3.12 script. A GitHub Actions workflow runs it four times a
day. The script scrapes the AIUB notices listing, compares the notice URLs with a list stored in
the repo (`state/seen.json`), gives each new title a category and summary with GitHub Models (with
a keyword fallback), and sends one Telegram message per new notice. The job then commits its state
files back to the repo. It has no server and no database.

The twelve sections below follow the arc42 template. Each one names the source files it is based on.

## Quick tour

For a ten-minute overview, read sections [1](01-introduction-and-goals.md),
[3](03-context-and-scope.md), [4](04-solution-strategy.md) and [5](05-building-block-view.md).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the bot does, its key features, its quality goals and its owner |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Python 3.12, two libraries, GitHub-hosted runners, no database, no paid services |
| 3 | [Context and scope](03-context-and-scope.md) | The bot's partners (AIUB page, GitHub Models, Telegram, GitHub Actions) and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | Why each main choice was made, with links to the ADRs |
| 5 | [Building block view](05-building-block-view.md) | The workflow, the orchestrator and the three helper modules, and the functions in the orchestrator |
| 6 | [Runtime view](06-runtime-view.md) | The main run, the first (seeding) run, an outage, and a manual test |
| 7 | [Deployment view](07-deployment-view.md) | The GitHub Actions job, its schedule, secrets and the local run |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Secrets, state files, error handling, escaping and configuration |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The index of the seven ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and six quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known gaps, ordered by impact |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and the docs |

Related pillars: [C4 model](../03-c4-model/README.md) holds the diagrams this section set links to.
[ADRs](../04-adr/README.md) hold the decision records. [RTM](../05-rtm/README.md) holds the
requirements and their status.

**Evidence:** `README.md`, `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `.github/workflows/check-notices.yml`
