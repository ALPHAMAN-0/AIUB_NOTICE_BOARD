# C4 Level 1: System Context, AIUB Notice Bot

This diagram shows the bot as one box, the owner who uses it, and the external systems it calls.
It is for everyone.

```mermaid
flowchart TB
    owner(["<b>Owner</b><br/>[Person]<br/>Receives notices on the phone and sets the secrets"])
    bot["<b>AIUB Notice Bot</b><br/>[Software System]<br/>Finds new AIUB notices and sends one Telegram message per notice"]
    aiub["<b>AIUB Notices Page</b><br/>[External System]<br/>Lists the university notices as static HTML"]
    models["<b>GitHub Models API</b><br/>[External System]<br/>Returns a category and a one-line summary"]
    tg["<b>Telegram Bot API</b><br/>[External System]<br/>Delivers messages to the owner's chat"]

    owner -->|"Sets up secrets and schedule using<br/>[GitHub web UI]"| bot
    bot -->|"Reads the notices listing using<br/>[HTTPS GET]"| aiub
    bot -->|"Requests category and summary using<br/>[HTTPS JSON with GITHUB_TOKEN]"| models
    bot -->|"Sends one message per new notice using<br/>[HTTPS JSON with bot token]"| tg
    tg -->|"Delivers messages to<br/>[Telegram app]"| owner

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class owner c4person
    class bot c4system
    class aiub,models,tg c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Owner | Person | Telegram app | Creates the Telegram bot, sets the secrets and schedule, and reads the messages |
| AIUB Notice Bot | Software system | Python 3.12 on GitHub Actions | Checks the notices page and sends new notices |
| AIUB Notices Page | External system | Static HTML on www.aiub.edu | Lists the notices; often blocks traffic from outside Bangladesh |
| GitHub Models API | External system | HTTPS chat completions | Returns the category and summary for a notice title |
| Telegram Bot API | External system | HTTPS `sendMessage` | Delivers messages to the owner's chat |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Owner | AIUB Notice Bot | Sets up secrets and schedule | GitHub web UI |
| AIUB Notice Bot | AIUB Notices Page | Reads the notices listing | HTTPS GET (`requests`) |
| AIUB Notice Bot | GitHub Models API | Requests category and summary | HTTPS POST JSON, `GITHUB_TOKEN` |
| AIUB Notice Bot | Telegram Bot API | Sends one message per new notice | HTTPS POST JSON, bot token |
| Telegram Bot API | Owner | Delivers messages to the owner's chat | Telegram app |

**Evidence:** `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `.github/workflows/check-notices.yml`, `.env.example`
