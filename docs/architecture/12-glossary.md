# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| AIUB | American International University-Bangladesh, the university whose notices are watched. |
| Notice | One item on the AIUB notices listing: title, date and detail-page URL. |
| Seen set | The set of notice URLs already handled, stored in `state/seen.json`. |
| Dedup | Skipping notices whose URL is already in the seen set. |
| Seed | Recording notices as seen without sending messages. Happens on the first run and after a burst. |
| Flood guard | The rule that seeds silently when more than 15 new URLs appear in one run (`DEFAULT_FLOOD_THRESHOLD`). |
| Heartbeat | The file `state/last_check.txt`, which holds the UTC date of the last successful run. It also keeps the scheduled workflow active. |
| Outage | A run where the AIUB site cannot be fetched after all retries. Tracked in state/outage.json, which is created only during an outage. |
| Category | One of eight labels: Exam, Registration / Add-Drop, Admission, Result, Fee / Scholarship, Holiday, Event, General. |
| Keyword fallback | The rule in `src/classifier.py` that picks a category from words in the title. Used when GitHub Models is not available. |
| GitHub Models | GitHub's hosted model API. The bot uses it through `GITHUB_TOKEN`. |
| `GITHUB_TOKEN` | The token GitHub Actions provides to each run. The workflow grants it `models: read`. |
| Telegram bot | The bot created with BotFather. It sends the messages. |
| Chat ID | The Telegram ID of the recipient chat. |
| `AIUB_PROXY` | Optional proxy URL used only for the scrape. |
| Dhaka time | Asia/Dhaka, UTC+6, no daylight saving. |
| Cron | The UTC schedule syntax used by GitHub Actions. |
| Dry run | `--dry-run`: parses and classifies, prints results, sends nothing and writes nothing. |
| Test mode | `--test` or workflow mode `test`: sends one synthetic Telegram message. |
| Skip commit | The text `[skip ci]` in the state commit message. It stops that commit from starting another workflow run. |
