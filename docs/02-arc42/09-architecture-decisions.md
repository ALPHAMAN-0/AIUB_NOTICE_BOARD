# 9. Architecture decisions

Each decision is recorded in the [ADR folder](../04-adr/README.md), in MADR format. The index there
is the source of truth for status and dates.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-use-python-with-requests-and-beautifulsoup.md) | Use Python with requests and BeautifulSoup | accepted | 2026-06-19 |
| [0003](../04-adr/0003-store-state-as-json-files-in-git.md) | Store state as JSON files in git | accepted | 2026-06-19 |
| [0004](../04-adr/0004-deliver-notices-via-telegram-bot-api.md) | Deliver notices via Telegram Bot API | accepted | 2026-06-19 |
| [0005](../04-adr/0005-classify-with-github-models-and-keyword-fallback.md) | Classify with GitHub Models and a keyword fallback | accepted | 2026-06-19 |
| [0006](../04-adr/0006-skip-run-and-alert-on-site-outage.md) | Skip the run and alert on site outage | accepted | 2026-07-03 |
| [0007](../04-adr/0007-run-the-check-on-github-actions-schedule.md) | Run the check on a GitHub Actions schedule | accepted | 2026-06-19 |

**Evidence:** `docs/04-adr/README.md`, `.github/workflows/check-notices.yml`, `src/`
