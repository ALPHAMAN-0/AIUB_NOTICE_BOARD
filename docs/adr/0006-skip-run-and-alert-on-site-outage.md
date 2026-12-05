# ADR-0006: Skip the run and alert on site outage

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The AIUB site is often unreachable from outside Bangladesh, and the README reports a June 2026 outage. GitHub's runners are outside Bangladesh. A failed run would turn the workflow red four times a day, and GitHub would email failures. The owner still needs to know if the site stays down for a long time.

## Decision
When the listing cannot be fetched after all retries, the run logs the error and exits 0. State is not changed. The outage start time is kept in `state/outage.json`. After 24 hours the bot sends a Telegram warning, at most once a day. When the site is back and parses normally, a recovery message is sent.

## Alternatives Considered
### Alternative 1: Fail the run
- **Pros**: The failure is visible in Actions.
- **Cons**: Red runs four times a day during an outage. Failure emails. Noise for a problem the bot cannot fix.
- **Why not**: The README says a blocked site is not a pipeline bug.

### Alternative 2: Skip silently, no alert
- **Pros**: Simplest code.
- **Cons**: The owner does not learn about a long outage.
- **Why not**: The README requires an alert after 24 hours. (inferred for the reason)

## Consequences
### Positive
- The workflow stays green during outages.
- The owner learns about a long outage without any log reading.
### Negative
- Outages shorter than 24 hours are not announced.
- The bot may miss notices that scroll off the listing during a long outage.
### Risks
- If Telegram is also down, the alert fails and is retried on a later run.
- The outage file keeps the schedule active through a daily commit.
