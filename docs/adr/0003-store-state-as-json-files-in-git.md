# ADR-0003: Store state as JSON files in git

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The bot must remember which notice URLs it has already handled between runs. The README says there is no server and no paid API. The runner is stateless, so each run starts with a fresh checkout. The repo is public.

## Decision
We keep state as plain files in `state/`: `seen.json` for the seen URLs, `last_check.txt` for the daily heartbeat, and `outage.json` during an outage. The workflow commits these files back to the repo when they change, with the `[skip ci]` marker.

## Alternatives Considered
### Alternative 1: Hosted database
- **Pros**: Proper queries and concurrency control.
- **Cons**: Needs an account and possibly a paid plan. Adds a second service to run.
- **Why not**: The README rules out a server and paid services. (inferred for the database specifics)

### Alternative 2: Actions cache
- **Pros**: No commits to the repo.
- **Cons**: Caches can be evicted. A missing cache looks like a first run and triggers a silent re-seed.
- **Why not**: The repo does not say. (inferred)

## Consequences
### Positive
- No extra service. The git history shows every state change.
- The daily heartbeat commit keeps the schedule active (see ADR-0006 for the outage variant).
### Negative
- The repo gets a commit every day.
- The state files are public, because the repo is public.
### Risks
- A failed push loses the state update. The next run then sends the same notices again (see [risk R5](../architecture/11-risks-and-technical-debt.md)).
- Two writers could conflict. The workflow rebases before pushing, and a concurrency group runs one job at a time.
