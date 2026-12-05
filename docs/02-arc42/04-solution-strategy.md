# 4. Solution strategy

The strategy is a small script on a schedule, with state in git and two free external APIs.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Small code that parses static HTML and makes HTTP calls | Python 3.12, `requests` and `beautifulsoup4`, no web framework and no browser | [ADR-0002](../04-adr/0002-use-python-with-requests-and-beautifulsoup.md) |
| Remember seen notices with no server | State as JSON files committed to the repo; the git history records changes | [ADR-0003](../04-adr/0003-store-state-as-json-files-in-git.md) |
| Deliver each notice to a phone for free | Telegram Bot API, one message per notice, HTML-escaped text | [ADR-0004](../04-adr/0004-deliver-notices-via-telegram-bot-api.md) |
| AI summaries with no extra key | GitHub Models with the built-in token; keyword rules when the model is unavailable | [ADR-0005](../04-adr/0005-classify-with-github-models-and-keyword-fallback.md) |
| A blocked site must not turn the workflow red | On outage, skip the run (exit 0) and alert after 24 hours | [ADR-0006](../04-adr/0006-skip-run-and-alert-on-site-outage.md) |
| Run without a server, four times a day | GitHub Actions `schedule` with `workflow_dispatch`, queued runs | [ADR-0007](../04-adr/0007-run-the-check-on-github-actions-schedule.md) |
| Dedupe reliably | Key by URL, not by title, because the URL is stable | [ADR-0003](../04-adr/0003-store-state-as-json-files-in-git.md) |
| Schedule in UTC | Each Dhaka time is written as Dhaka minus 6 hours; Bangladesh has no DST | Not applicable: a configuration detail, not a decision. |

## How the quality goals are met

- **Reliability:** a notice is marked seen only after its send succeeds, so a failed send is retried (`src/main.py`).
- **No duplicates:** URLs are compared with `state/seen.json` on each run.
- **Low cost:** free services only, and no server.
- **Secrets:** read from the environment and GitHub secrets only.

## Structure

One orchestrator module (`src/main.py`) calls three single-purpose modules (`src/scraper.py`,
`src/classifier.py`, `src/notifier.py`). The three modules do not call each other. The orchestrator
owns all state. See [C4 Level 3](../03-c4-model/03-component.md).

Decision records: see [section 9](09-architecture-decisions.md).

**Evidence:** `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `.github/workflows/check-notices.yml`
