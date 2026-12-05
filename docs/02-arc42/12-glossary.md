# 12. Glossary

Terms in alphabetical order.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record. See the [ADR folder](../04-adr/README.md). |
| AIUB | American International University-Bangladesh, the university whose notices are watched. |
| AIUB_PROXY | Optional environment variable: a proxy URL used only for the scrape. |
| arc42 | The twelve-section architecture template used in this folder. |
| Category | One of eight labels: Exam, Registration / Add-Drop, Admission, Result, Fee / Scholarship, Holiday, Event, General. |
| C4 | The model for architecture diagrams, at four zoom levels. See the [C4 folder](../03-c4-model/README.md). |
| Chat ID | The Telegram ID of the recipient chat (`TELEGRAM_CHAT_ID`). |
| Cron | The UTC schedule syntax used by GitHub Actions. |
| Dedupe | Skipping notices whose URL is already in the seen set. |
| Dhaka time | Asia/Dhaka, UTC+6, with no daylight saving. |
| Dry run | `--dry-run`: parses and classifies, prints results, and sends and writes nothing. |
| Flood guard | The rule that seeds silently when more than 15 new URLs appear in one run (`DEFAULT_FLOOD_THRESHOLD`). |
| GitHub Models | GitHub's hosted model API. The bot uses it through `GITHUB_TOKEN`. |
| GITHUB_TOKEN | The token GitHub Actions provides to each run. The workflow grants it `models: read`. |
| Heartbeat | The file `state/last_check.txt`, which holds the UTC date of the last successful run. It also keeps the scheduled workflow active. |
| Keyword fallback | The rule in `src/classifier.py` that picks a category from words in the title. Used when GitHub Models is not available. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Notice | One item on the AIUB notices listing: title, date and detail-page URL. |
| Outage | A run where the AIUB site cannot be fetched after all retries. Tracked in `state/outage.json`, which exists only during an outage. |
| Owner | The person who created the Telegram bot and receives the messages. |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md). |
| Seed | Recording notices as seen without sending messages. Happens on the first run and after a burst. |
| Seen set | The set of notice URLs already handled, stored in `state/seen.json`. |
| Telegram bot | The bot created with BotFather. It sends the messages. |
| Test mode | `--test`, or workflow mode `test`: sends one synthetic Telegram message. |
| `[skip ci]` | The text in the state commit message. It stops that commit from starting another workflow run. |
