# Architecture Decision Records

This folder records the significant technical decisions of the AIUB Notice Bot in the
[MADR](https://adr.github.io/madr/) format (version 4): one file per decision, numbered, never
deleted. Start with [template.md](template.md) for a new record.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-python-with-requests-and-beautifulsoup.md) | Use Python with requests and BeautifulSoup | accepted | 2026-06-19 |
| [0003](0003-store-state-as-json-files-in-git.md) | Store state as JSON files in git | accepted | 2026-06-19 |
| [0004](0004-deliver-notices-via-telegram-bot-api.md) | Deliver notices via Telegram Bot API | accepted | 2026-06-19 |
| [0005](0005-classify-with-github-models-and-keyword-fallback.md) | Classify with GitHub Models and a keyword fallback | accepted | 2026-06-19 |
| [0006](0006-skip-run-and-alert-on-site-outage.md) | Skip the run and alert on site outage | accepted | 2026-07-03 |
| [0007](0007-run-the-check-on-github-actions-schedule.md) | Run the check on a GitHub Actions schedule | accepted | 2026-06-19 |

Dates are the earliest git evidence for each decision. ADR-0002 to ADR-0006 were backfilled from
the code. ADR-0001 is the record of the decision to keep these records. ADR-0007 was added on
2026-12-06 for a decision the code already shows. Points the code does not explain are marked
(inferred) in each record.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`. Commit it with the code change it describes (or open a
   pull request with that change).
3. Set `status: accepted` once the change is on `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
