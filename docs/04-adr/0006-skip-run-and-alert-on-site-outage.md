---
status: accepted
date: 2026-07-03
decision-makers: project maintainers
---

# Skip the run and alert on site outage

## Context and Problem Statement

The AIUB site is often unreachable from outside Bangladesh, and GitHub's runners are outside
Bangladesh. The README reports a June 2026 outage. A failed run would turn the workflow red four
times a day and make GitHub send failure emails, for a problem the bot cannot fix. The owner still
needs to know if the site stays down for a long time. How should an unreachable site be handled?

## Decision Drivers

* A blocked site is not a pipeline bug.
* Failed runs create noise.
* The owner must learn about a long outage.

## Considered Options

* Skip the run (exit 0), keep state, and send an alert after 24 hours
* Fail the run
* Skip silently, with no alert

## Decision Outcome

Chosen option: "Skip the run (exit 0), keep state, and send an alert after 24 hours", because the
workflow stays green during an outage, and the owner still hears about a long outage.

### Consequences

* Good, because the workflow stays green during outages.
* Good, because the owner learns about a long outage without reading any log.
* Bad, because outages shorter than 24 hours are not announced.
* Bad, because the bot may miss notices that scroll off the listing during a long outage.

### Confirmation

`handle_outage` in `src/main.py` logs the error, keeps the seen set unchanged, writes
`state/outage.json` (`since`, `last_attempt`, `last_alert`) and returns 0. It sends an alert when
the outage is at least 24 hours old and the last alert is at least 24 hours old. `handle_recovery`
sends a recovery message after a successful parse, if an alert was sent. In `--dry-run` the same
function returns 1 and writes nothing.

## Pros and Cons of the Options

### Fail the run

* Good, because the failure is visible in Actions.
* Bad, because the workflow is red four times a day during an outage, and GitHub sends failure emails.

### Skip silently, with no alert

* Good, because it is the simplest code.
* Bad, because the owner does not learn about a long outage (the README requires an alert after 24 hours).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/main.py` (`handle_outage`, `handle_recovery`, `OUTAGE_ALERT_AFTER_HOURS`),
`src/notifier.py` (`send_outage_alert`, `send_recovery`), `README.md`. Earliest git evidence:
commit `a32dfea` on 2026-07-03 ("enhance outage handling and notification system"). The original
reasoning was not recorded; points marked (inferred) are reconstructed.

Risks: if Telegram is also down, the alert fails and is retried on a later run. The outage file
keeps the schedule active through a daily commit.
