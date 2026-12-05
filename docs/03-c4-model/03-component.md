# C4 Level 3: Component, Notice Check Job

This diagram zooms into the Notice Check Job. The job is one Python process made of four modules
in `src/`. The Orchestrator owns all state. The other three modules do not call each other.
No other container gets a component diagram: the Workflow Schedule is one YAML file and the State
Files are plain data.

```mermaid
flowchart TB
    wf["<b>Workflow Schedule</b><br/>[Container: GitHub Actions]"]
    state[("<b>State Files</b><br/>[Container: state/ folder]")]
    aiub["<b>AIUB Notices Page</b><br/>[External System]"]
    models["<b>GitHub Models API</b><br/>[External System]"]
    tg["<b>Telegram Bot API</b><br/>[External System]"]
    subgraph jobBoundary ["Notice Check Job [Container: Python 3.12]"]
        orch["<b>Orchestrator</b><br/>[Component: src/main.py]<br/>Runs the check, dedupes, seeds, handles outages, saves state"]
        scr["<b>Scraper</b><br/>[Component: src/scraper.py]<br/>Fetches the listing with retries and parses notices"]
        cls["<b>Classifier</b><br/>[Component: src/classifier.py]<br/>Gives each title a category and a summary, with a keyword fallback"]
        ntf["<b>Notifier</b><br/>[Component: src/notifier.py]<br/>Formats and sends Telegram messages"]
    end

    wf -->|"Starts the job with the mode input using<br/>[CLI flags]"| orch
    orch -->|"Asks for the notices using<br/>[function call]"| scr
    orch -->|"Asks for category and summary per new title using<br/>[function call]"| cls
    orch -->|"Asks to send each new notice using<br/>[function call]"| ntf
    orch -->|"Reads and writes seen URLs, heartbeat and outage record using<br/>[JSON files]"| state
    scr -->|"Fetches the listing using<br/>[HTTPS GET]"| aiub
    cls -->|"Requests a category and summary using<br/>[HTTPS JSON]"| models
    ntf -->|"Sends the message using<br/>[HTTPS JSON]"| tg

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class wf,state c4container
    class orch,scr,cls,ntf c4component
    class aiub,models,tg c4external
    style jobBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Orchestrator | Component | Python, `argparse` | Loads `.env`, reads the environment, runs the flow, owns state, handles outage and recovery | `src/main.py` |
| Scraper | Component | `requests`, `beautifulsoup4` | Fetches the listing (three attempts, waits of 5 and 15 s), parses `div.notification` items into notices | `src/scraper.py` |
| Classifier | Component | `requests` | Calls GitHub Models for category and summary; falls back to keyword rules on any failure | `src/classifier.py` |
| Notifier | Component | `requests` | Formats the HTML message, escapes text, and sends it through `sendMessage` | `src/notifier.py` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Workflow Schedule | Orchestrator | Starts the run with no flag, or with `--test` in test mode | CLI |
| Orchestrator | Scraper | Calls `fetch_notices()` | Function call |
| Orchestrator | Classifier | Calls `classify(title, token)` for each unseen notice | Function call |
| Orchestrator | Notifier | Calls `send_notice`, `send_outage_alert`, `send_recovery` or `send_test` | Function call |
| Orchestrator | State Files | Reads and writes `seen.json`, `last_check.txt`, `outage.json` | JSON, text |
| Scraper | AIUB Notices Page | Fetches `https://www.aiub.edu/category/notices` | HTTPS GET |
| Classifier | GitHub Models API | Posts the title with the system prompt | HTTPS POST JSON |
| Notifier | Telegram Bot API | Posts to `sendMessage` | HTTPS POST JSON |

**Evidence:** `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`
