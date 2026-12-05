# arc42 architecture documentation

Last updated: 2026-12-05

The bot is a small Python script that runs on a schedule in GitHub Actions. It
scrapes the AIUB notices listing, compares it with a list of seen notice URLs
stored in the repo, classifies new notices with GitHub Models (with a keyword
fallback), and sends one Telegram message per new notice. It commits its state
files back to the repo.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decision records are in [../adr/](../adr/README.md). Requirements are in
[../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
