# 4. Solution strategy

| Choice | Why | Decision record |
|--------|-----|-----------------|
| Python 3.12, `requests` and `beautifulsoup4`, no web framework | A small script that parses static HTML and makes HTTP calls. | [ADR-0002](../adr/0002-use-python-with-requests-and-beautifulsoup.md) |
| State as JSON files committed to the repo | No database and no server. The git history records changes. | [ADR-0003](../adr/0003-store-state-as-json-files-in-git.md) |
| Telegram Bot API for delivery | Free, and it reaches the owner's phone with one message per notice. | [ADR-0004](../adr/0004-deliver-notices-via-telegram-bot-api.md) |
| GitHub Models with the built-in token, keyword fallback | AI summaries with no extra key. The bot still works without the model. | [ADR-0005](../adr/0005-classify-with-github-models-and-keyword-fallback.md) |
| On outage, skip the run and alert after 24 hours | A blocked site is expected, so the workflow stays green. | [ADR-0006](../adr/0006-skip-run-and-alert-on-site-outage.md) |
| Dedup by URL, not by title | A URL is stable. The code treats it as the key. | [ADR-0003](../adr/0003-store-state-as-json-files-in-git.md) |
| Schedule in UTC cron lines, written as Dhaka time minus 6 hours | GitHub cron is UTC only. Bangladesh has no DST. | Not applicable: a configuration detail, not a decision record. |

Structure: one orchestrator module (`src/main.py`) calls three single-purpose
modules (`src/scraper.py`, `src/classifier.py`, `src/notifier.py`). The modules
do not call each other. The orchestrator owns all state.

Decision records: see [section 9](09-architecture-decisions.md).
