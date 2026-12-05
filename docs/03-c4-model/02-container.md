# C4 Level 2: Container, AIUB Notice Bot

This diagram zooms into the bot. It shows the three runnable or stored parts, the optional proxy,
and the external systems. It is for technical readers.

```mermaid
flowchart TB
    owner(["<b>Owner</b><br/>[Person]"])
    subgraph boundary ["AIUB Notice Bot [Software System]"]
        wf["<b>Workflow Schedule</b><br/>[Container: GitHub Actions workflow]<br/>Starts the job four times a day or by hand, and commits state"]
        job["<b>Notice Check Job</b><br/>[Container: Python 3.12 script]<br/>Scrapes, deduplicates, classifies and notifies"]
        state[("<b>State Files</b><br/>[Container: JSON and text files in state/]<br/>Seen URLs, daily heartbeat, outage record")]
    end
    aiub["<b>AIUB Notices Page</b><br/>[External System]"]
    proxy["<b>Optional Proxy</b><br/>[External System]<br/>Bangladesh exit for the scrape"]
    models["<b>GitHub Models API</b><br/>[External System]"]
    tg["<b>Telegram Bot API</b><br/>[External System]"]

    owner -->|"Sets secrets and runs manually using<br/>[GitHub web UI]"| wf
    wf -->|"Starts the job with mode input using<br/>[GitHub Actions]"| job
    job -->|"Reads and writes seen URLs and heartbeat using<br/>[JSON files]"| state
    wf -->|"Commits changed state files using<br/>[git push]"| state
    job -->|"Fetches the notices listing using<br/>[HTTPS GET]"| aiub
    job -->|"Routes the scrape through, when AIUB_PROXY is set, using<br/>[HTTP proxy]"| proxy
    proxy -->|"Forwards the request to<br/>[HTTPS]"| aiub
    job -->|"Requests category and summary using<br/>[HTTPS JSON]"| models
    job -->|"Sends one message per new notice using<br/>[HTTPS JSON]"| tg
    tg -->|"Delivers messages to<br/>[Telegram app]"| owner

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class owner c4person
    class wf,job c4container
    class state c4container
    class aiub,proxy,models,tg c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Owner | Person | Telegram app, GitHub web UI | Sets secrets and schedule, reads messages |
| Workflow Schedule | Container | GitHub Actions (`.github/workflows/check-notices.yml`) | Runs the job at four cron times and by manual dispatch; commits `state/` when it changed |
| Notice Check Job | Container | Python 3.12, `requests`, `beautifulsoup4` | Runs one check: scrape, dedupe, classify, notify, save state |
| State Files | Container | JSON and text in the repository's `state/` folder | Holds `seen.json`, `last_check.txt` and, during an outage, `outage.json` |
| AIUB Notices Page | External system | Static HTML | Source of the notices |
| Optional Proxy | External system | HTTP proxy (`AIUB_PROXY`) | Carries only the scrape when set |
| GitHub Models API | External system | HTTPS chat completions | Classification and summary |
| Telegram Bot API | External system | HTTPS `sendMessage` | Message delivery |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Owner | Workflow Schedule | Sets secrets, schedule and manual mode | GitHub web UI |
| Workflow Schedule | Notice Check Job | Starts the job with the `mode` input | GitHub Actions |
| Notice Check Job | State Files | Reads and writes seen URLs, heartbeat and outage record | JSON files |
| Workflow Schedule | State Files | Commits changed state with `[skip ci]` and pushes | git |
| Notice Check Job | AIUB Notices Page | Fetches the listing, with three attempts | HTTPS GET, `requests` |
| Notice Check Job | Optional Proxy | Routes the scrape when `AIUB_PROXY` is set | HTTP proxy |
| Notice Check Job | GitHub Models API | Requests category and summary (20 s timeout) | HTTPS POST JSON |
| Notice Check Job | Telegram Bot API | Sends one message per new notice (20 s timeout) | HTTPS POST JSON |
| Telegram Bot API | Owner | Delivers messages | Telegram app |

The Telegram and GitHub Models calls never go through the proxy (`src/scraper.py`).

**Evidence:** `.github/workflows/check-notices.yml`, `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `state/`
