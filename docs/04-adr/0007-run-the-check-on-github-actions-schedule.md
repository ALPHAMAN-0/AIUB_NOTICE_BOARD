---
status: accepted
date: 2026-06-19
decision-makers: project maintainers
---

# Run the check on a GitHub Actions schedule

## Context and Problem Statement

The bot must check the AIUB notices page four times a day, without the owner's machine being on,
and it must have no server. Where and how should the job run?

## Decision Drivers

* No server and no paid hosting.
* The check runs while the owner's laptop is off.
* The job must be started on a schedule and by hand, with a `test` mode.

## Considered Options

* GitHub Actions `schedule` (cron) with `workflow_dispatch`
* A server or VPS that the owner runs
* A cloud function with its own scheduler
* The owner's own machine, run by hand or by a local scheduler

## Decision Outcome

Chosen option: "GitHub Actions `schedule` with `workflow_dispatch`", because it is free for a
public repo, needs no server, and runs on GitHub's computers when the owner's machine is off.

### Consequences

* Good, because there is no server to run, and the schedule and secrets live in the repo settings.
* Good, because a manual run with `mode` set to `test` or `run` uses the same workflow.
* Bad, because GitHub disables schedules on public repos after 60 days without activity, so a daily state commit is needed (see ADR-0003).
* Bad, because GitHub may delay scheduled runs under load.
* Bad, because the AIUB site blocks traffic from outside Bangladesh, and GitHub's runners are outside it (see ADR-0006).

### Confirmation

`.github/workflows/check-notices.yml` defines four `cron` lines (03:00, 07:00, 11:00 and 15:00 UTC,
which is 09:00, 13:00, 17:00 and 21:00 Asia/Dhaka), a `workflow_dispatch` input named `mode`, and a
`concurrency` group that queues overlapping runs.

## Pros and Cons of the Options

### A server or VPS that the owner runs

* Good, because the owner controls the network location, which could be inside Bangladesh (inferred).
* Bad, because it needs a server, which the README rules out.

### A cloud function with its own scheduler

* Good, because it can run on a schedule without a server the owner manages.
* Bad, because it adds a second platform and possibly cost (inferred from the no-paid-service rule).

### The owner's own machine

* Good, because it can run from inside Bangladesh (inferred).
* Bad, because it only runs when the machine is on, which the README rules out.

## More Information

Recorded on 2026-12-06 from the code. This is a new record: no earlier ADR covered hosting. Evidence: `.github/workflows/check-notices.yml`,
`README.md`. Earliest git evidence: the workflow file was added in commit `bd7205e` on 2026-06-19.
The original reasoning was not recorded; points marked (inferred) are reconstructed.

GitHub cron is UTC only. Each Dhaka time is written in the workflow as Dhaka time minus six hours.
Bangladesh has no daylight saving time, so the offset is fixed.
