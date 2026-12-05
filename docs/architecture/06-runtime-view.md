# 6. Runtime view

## Scenario 1: scheduled run finds a new notice

```mermaid
sequenceDiagram
    participant Cron as GitHub schedule
    participant Main as src/main.py
    participant Scr as Scraper
    participant Cls as Classifier
    participant Tg as Telegram API
    participant Repo as state folder
    Cron->>Main: start run with no mode input
    Main->>Scr: fetch_notices()
    Scr-->>Main: list of notices
    Main->>Main: compare URLs with seen.json
    loop each unseen notice
        Main->>Cls: classify(title, token)
        Cls-->>Main: category and summary
        Main->>Tg: sendMessage
        Tg-->>Main: ok
    end
    Main->>Repo: save seen.json and last_check.txt
    Cron->>Repo: workflow commits state with skip ci
```

If a send fails, the URL is not added to the seen set. The next run tries again.

## Scenario 2: first run seeds silently

1. `load_seen` finds no file, or a file with zero URLs. It reports a first run.
2. `run` records all scraped URLs in `state/seen.json`, writes the heartbeat and sends nothing.

Source: `src/main.py`.

## Scenario 3: site unreachable after retries

1. `fetch_notices` makes three attempts (waits of 5 and 15 seconds) and then raises.
2. `handle_outage` logs the error and returns 0. The seen set is not changed.
3. `state/outage.json` records `since`, `last_attempt` and `last_alert`.
4. After 24 hours of outage, the bot sends a Telegram warning. It repeats at most once a day.
5. On the next successful run, `handle_recovery` sends a recovery message if an alert was sent, and removes the outage file.

Source: `src/main.py`, `src/scraper.py`, `src/notifier.py`, `README.md`.

## Scenario 4: manual test

`mode` set to `test` runs `python src/main.py --test`. One synthetic message is
sent. No state is read, written or committed. Source: `.github/workflows/check-notices.yml`.
