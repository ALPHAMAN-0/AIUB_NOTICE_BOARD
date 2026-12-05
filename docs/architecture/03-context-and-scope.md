# 3. Context and scope

## Business context

| Partner | Input to the bot | Output from the bot |
|---------|------------------|---------------------|
| AIUB notices page | Notice listing (HTML) | None (read only) |
| Telegram Bot API | Bot token, chat ID | Messages to the owner's chat |
| GitHub Models API | Notice title, token | Category and one-line summary |
| GitHub Actions | Schedule, secrets | Runs the job, stores the state commit |

The owner is the person who created the Telegram bot and receives the messages.

## Technical context

```mermaid
flowchart LR
    Cron["GitHub Actions schedule"] -->|"starts job"| Bot["Notice bot src/main.py"]
    Manual["Manual dispatch with mode"] -->|"starts job"| Bot
    Bot -->|"HTTPS GET notices listing"| AIUB["AIUB notices page"]
    Bot -->|"chat completions with GITHUB_TOKEN"| Models["GitHub Models API"]
    Bot -->|"sendMessage with bot token"| Telegram["Telegram Bot API"]
    Telegram -->|"message"| Owner["Owner Telegram chat"]
    Bot -->|"state commit and push"| Repo["Git repo state folder"]
```

| Channel | Protocol | Notes |
|---------|----------|-------|
| Scrape | HTTPS GET with `requests` | Optional proxy from `AIUB_PROXY`, used for this call only. |
| Classify | HTTPS POST, JSON | Model `openai/gpt-4o-mini` by default. Timeout 20 seconds. |
| Notify | HTTPS POST, JSON | Telegram `sendMessage`, HTML parse mode, link preview off. |
| Persist | `git commit` and `git push` in the workflow | Uses the built-in token. Commit message ends with `[skip ci]`. |

Source: `src/scraper.py`, `src/classifier.py`, `src/notifier.py`,
`.github/workflows/check-notices.yml`.

## Scope

In scope: finding new notices on the listing page, classifying them, sending
Telegram messages, tracking outages, and storing state.

Out of scope: reading notice detail pages, a web interface, multiple chats or
users, and notices beyond the first page of the listing (the page shows about 20
items, per `README.md`).
