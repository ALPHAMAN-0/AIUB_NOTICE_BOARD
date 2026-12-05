# 1. Introduction and goals

The bot watches the [AIUB notices page](https://www.aiub.edu/category/notices). When a notice
appears that the bot has not seen before, it sends a Telegram message with the notice's category,
title, date, a one-line summary and a link. It runs four times a day on GitHub Actions. It needs
no server and no paid API key.

## Requirements overview

- Read the notices listing (title, date, detail-page URL). Source: `src/scraper.py`.
- Find notices whose URL is not in `state/seen.json`. Source: `src/main.py`.
- Seed silently on the first run and after an abnormal burst of more than 15 new URLs. Source: `src/main.py`.
- Give each notice one of eight categories and a one-line summary with GitHub Models, with a keyword fallback. Source: `src/classifier.py`.
- Send one Telegram message per new notice. Source: `src/notifier.py`.
- Track site outages: alert the owner after 24 hours and confirm recovery. Source: `src/main.py`, `src/notifier.py`.
- Support a `test` mode (one message) and a `--dry-run` mode (no sends, no writes). Source: `src/main.py`.

The full list, with IDs and status, is in the [RTM](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Reliability: a new notice is delivered and is not lost if a send fails ([FR-02](../05-rtm/README.md#functional-requirements), [NFR-04](../05-rtm/README.md#non-functional-requirements)) | The README's main promise is a message for every new notice (inferred ordering) |
| 2 | Functional suitability: no duplicate messages, by URL ([FR-02](../05-rtm/README.md#functional-requirements)) | A sent URL is recorded and not sent again (inferred ordering) |
| 3 | Security: tokens come from the environment, never from the repo ([NFR-02](../05-rtm/README.md#non-functional-requirements)) | The `.env.example` file and the workflow secrets show this intent (inferred ordering) |
| 4 | Economic cost (not an ISO 25010 name): free to run ([NFR-07](../05-rtm/README.md#non-functional-requirements)) | The README says the bot is free to run (inferred ordering) |

Priorities are read from the code and the README. They are inferred, not stated by the owner.

## Stakeholders

| Role | Expectation |
|------|-------------|
| Owner | Receives timely Telegram messages. Creates the bot and sets the secrets and schedule. |
| Subscribers (if any, for a fork) | Receive only genuinely new notices. |
| Maintainers and contributors | Need to understand the modules and the state files. |

The README addresses the owner as the person who receives the messages. No other stakeholders are
named in the repo.

**Evidence:** `README.md`, `.github/workflows/check-notices.yml`, `.env.example`, `src/main.py`
