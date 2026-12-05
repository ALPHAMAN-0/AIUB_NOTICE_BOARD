---
status: accepted
date: 2026-06-19
decision-makers: project maintainers
---

# Store state as JSON files in git

## Context and Problem Statement

The bot must remember which notice URLs it has already handled between runs. Each run on
GitHub Actions starts from a fresh checkout, so something outside the run has to hold the
state. The README rules out a server and paid services. How should state be stored?

## Decision Drivers

* No server and no paid service.
* Each run starts from a fresh checkout, so state must be kept outside the run.
* The state is small: a set of URLs, a daily date and, during an outage, two timestamps.

## Considered Options

* Plain files in `state/`, committed back to the repo
* Hosted database
* Actions cache

## Decision Outcome

Chosen option: "Plain files in `state/`, committed back to the repo", because it needs no
extra service, and the git history records every state change.

### Consequences

* Good, because there is no extra service to run, and the git history shows every state change.
* Good, because the daily heartbeat commit keeps the scheduled workflow active (see ADR-0006 for the outage variant).
* Bad, because the repo gets a commit every day.
* Bad, because the state files are public, since the repo is public.

### Confirmation

`src/main.py` reads and writes `state/seen.json`, `state/last_check.txt` and `state/outage.json`
(`load_seen`, `save_seen`, `write_heartbeat`, `handle_outage`). The workflow runs
`git add state` and commits only when there is a change, with the `[skip ci]` marker
(`.github/workflows/check-notices.yml`).

## Pros and Cons of the Options

### Hosted database

* Good, because it gives proper queries and concurrency control.
* Bad, because it needs an account and possibly a paid plan, and adds a second service (inferred from the README's no-server rule).

### Actions cache

* Good, because it makes no commits to the repo.
* Bad, because caches can be evicted. A missing cache looks like a first run and triggers a silent re-seed (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/main.py`, `state/`, `.github/workflows/check-notices.yml`. Earliest git evidence:
`state/seen.json` first appears in commit `bf6d221` on 2026-06-19. The original reasoning was
not recorded; points marked (inferred) are reconstructed.

Two writers could conflict. The workflow rebases on the default branch before it pushes, and
a concurrency group runs one job at a time. If the push fails, the state update is lost and
the next run sends the same notices again (see [risk R5](../02-arc42/11-risks-and-technical-debt.md)).
