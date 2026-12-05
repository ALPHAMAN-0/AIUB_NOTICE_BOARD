---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. The bot's choices (state in git, Telegram delivery,
outage handling) are spread across the README, the workflow file and code comments. How
should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must be found and read next to the code.
* Records must show the options that were considered, not only the result.
* The owner commits straight to `main`, so records must work without a review tool.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, changes in the same commit as the code it describes, and has a known structure
that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture (see [ADR index](README.md) for the rule) comes with a new ADR
in the same commit (or pull request) as the code change. The [ADR index](README.md) lists
every record. This is a process rule, so it is confirmed by review, not by a tool.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short (context, decision, consequences).
* Bad, because it has no standard place for the options that were rejected (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is separate from the code and its changes do not go through the code review (inferred).

### No written records

* Good, because nothing extra to maintain.
* Bad, because the reasons behind the design are lost (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the
commit that added the docs folder (`5d9c48e`, 2026-12-05). This record replaces the
2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The original
reasoning was not recorded; points marked (inferred) are reconstructed.

MADR: https://adr.github.io/madr/
