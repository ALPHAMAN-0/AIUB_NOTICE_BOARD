# 3. Context and scope

The bot sits between the AIUB notices page and the owner's Telegram chat. GitHub Actions runs it
and GitHub Models classifies the titles.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Owner | Bot token and chat ID (as secrets), the schedule, manual run requests | Telegram messages |
| AIUB Notices Page | Nothing: the bot only reads it | Notices listing as HTML |
| GitHub Models API | Notice title and the `GITHUB_TOKEN` | Category and one-line summary |
| Telegram Bot API | Message text, bot token and chat ID | Delivery result |
| GitHub Actions | Workflow file, schedule and secrets | Runs the job; receives the state commit |

## Technical context

[C4 Level 1: System Context](../03-c4-model/01-system-context.md) shows the bot and its external
systems. [C4 Level 2: Container](../03-c4-model/02-container.md) shows the parts inside it.

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Scrape | HTTPS GET with `requests` | Optional HTTP proxy from the `AIUB_PROXY` variable, used for this call only |
| Classify | HTTPS POST, JSON | `https://models.github.ai/inference/chat/completions`, model `openai/gpt-4o-mini` by default, 20-second timeout |
| Notify | HTTPS POST, JSON | Telegram `sendMessage`, HTML parse mode, link preview off, 20-second timeout |
| Persist | `git commit` and `git push` in the workflow | Built-in token. The commit message ends with `[skip ci]` |
| Trigger | GitHub cron and `workflow_dispatch` | Four cron lines and a manual `mode` input (`run` or `test`) |

## Scope

In scope: finding new notices on the listing page, classifying them, sending Telegram messages,
tracking outages, and storing state.

Out of scope: reading notice detail pages, a web interface, more than one chat or user, and
notices beyond the first page of the listing (the page shows about 20 items, per `README.md`).

**Evidence:** `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `.github/workflows/check-notices.yml`, `README.md`
