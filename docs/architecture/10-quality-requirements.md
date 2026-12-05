# 10. Quality requirements

## Quality tree

- Reliability
  - Every new notice is delivered, even if a run is skipped or a send fails
  - Silent when nothing is new
  - Site outages do not turn the workflow red
- Correctness
  - No notice is sent twice (by URL)
  - A site redesign does not overwrite state
- Cost
  - Runs free on public-repo Actions and free-tier APIs
- Security
  - No secret is committed
- Maintainability
  - Each module has one job, and a new category or message layout is a one-file change

## Quality scenarios

| ID | Quality | Scenario | Expected response | Evidence |
|----|---------|----------|-------------------|----------|
| QS-01 | Timeliness | A notice is posted between two scheduled runs. | It is sent at the next scheduled run. The longest wait is 12 hours (overnight). | Cron lines in `.github/workflows/check-notices.yml` |
| QS-02 | Correctness | The same notice appears on the next run. | It is not sent again, because its URL is in `state/seen.json`. | `src/main.py` `run` |
| QS-03 | Reliability | A Telegram send fails for one notice. | The notice is not marked as seen. It is retried on the next run. | `src/main.py` `run` |
| QS-04 | Availability | The site is unreachable for more than 24 hours. | One Telegram warning is sent, then at most one a day. A recovery message follows. | `src/main.py` `handle_outage` and `handle_recovery` |
| QS-05 | Robustness | The site returns a page with no notices. | The run exits 1 and state is not changed. The commit step is skipped. | `src/main.py`, workflow `Commit state if changed` step |
| QS-06 | Cost | GitHub Models is unavailable or no token is set. | Classification uses the keyword rule. Delivery continues. | `src/classifier.py` |

Each scenario describes behaviour the code is written to produce. None of them
is measured. No automated test checks them (see the
[traceability matrix](../requirements/traceability-matrix.md)).
