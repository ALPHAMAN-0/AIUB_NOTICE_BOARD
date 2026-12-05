# 6. Runtime view

Four scenarios cover the important flows: a run that finds new notices, the first run, an outage,
and a manual test.

## Scenario 1: scheduled run finds a new notice

```mermaid
sequenceDiagram
    participant Cron as Workflow Schedule
    participant Main as Orchestrator
    participant Scr as Scraper
    participant Cls as Classifier
    participant Ntf as Notifier
    participant Tg as Telegram Bot API
    participant State as State Files
    Cron->>Main: start run with no mode input
    Main->>Scr: fetch_notices()
    Scr-->>Main: list of notices
    Main->>State: load seen.json
    Main->>Main: keep notices whose URL is not seen
    loop each unseen notice
        Main->>Cls: classify(title, token)
        Cls-->>Main: category and summary
        Main->>Ntf: send_notice(...)
        Ntf->>Tg: sendMessage
        Tg-->>Ntf: ok
        Ntf-->>Main: sent
    end
    Main->>State: save seen.json and last_check.txt
    Cron->>State: workflow commits state with skip ci
```

If a send fails, its URL is not added to the seen set, so the next run tries again. Points to note:

- The seen set is saved once, after the loop. If the job stops in the middle of the loop (for
  example, a runner timeout), notices already sent are not in `seen.json` and are sent again on the next run.
- Classification never fails the run. Any error in the GitHub Models call falls back to the keyword rule.

Source: `src/main.py` (`run`), `src/classifier.py`, `src/notifier.py`, `.github/workflows/check-notices.yml`.

## Scenario 2: first run seeds silently

1. `load_seen` finds no file, or a file with zero URLs. It reports a first run.
2. `run` records all scraped URLs in `state/seen.json`, writes the heartbeat and sends nothing.

The same seeding happens when more than 15 new URLs appear in one run (the flood guard,
`DEFAULT_FLOOD_THRESHOLD`). Source: `src/main.py`.

## Scenario 3: site unreachable after retries

1. `fetch_notices` makes three attempts, with waits of 5 and 15 seconds, and then raises.
2. `handle_outage` logs the error and returns 0. The seen set is not changed.
3. `state/outage.json` records `since`, `last_attempt` and `last_alert`. `last_attempt` changes once a day, so the workflow commits once a day during an outage.
4. When the outage is at least 24 hours old, the bot sends a Telegram warning. It repeats at most once a day.
5. On the next run that parses the listing, `handle_recovery` sends a recovery message if an alert was sent, and removes the outage file.

Source: `src/main.py`, `src/scraper.py`, `src/notifier.py`, `README.md`.

## Scenario 4: manual test

`mode` set to `test` runs `python src/main.py --test`. One synthetic message is sent. No state is
read, written or committed. Source: `.github/workflows/check-notices.yml`, `src/main.py` (`main`).

**Evidence:** `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `.github/workflows/check-notices.yml`
