# 1. Introduction and goals

## Purpose

The bot watches the [AIUB notices page](https://www.aiub.edu/category/notices).
When a notice appears that it has not seen before, it sends a Telegram message
with the notice's category, title, date, a one-line summary and a link. It runs
four times a day in GitHub Actions. It needs no server and no paid API key.

Source: `README.md`, `.github/workflows/check-notices.yml`.

## Key features

- Scrape the notices listing (title, date, detail-page URL). Source: `src/scraper.py`.
- Detect unseen notices by URL against `state/seen.json`. Source: `src/main.py`.
- Seed silently on the first run and after an abnormal burst (more than 15 new URLs by default). Source: `src/main.py`.
- Classify each notice into one of eight categories and write a one-line summary with GitHub Models. A keyword rule is the fallback. Source: `src/classifier.py`.
- Send one Telegram message per new notice. Source: `src/notifier.py`.
- Track site outages. Alert the owner after 24 hours of outage and confirm recovery. Source: `src/main.py`, `src/notifier.py`.
- Support a `test` mode (one test message) and a `dry-run` mode (no sends, no writes). Source: `src/main.py`.

## Quality goals

| Priority | Goal | Meaning in this repo |
|----------|------|----------------------|
| 1 | Reliability of delivery | A new notice is sent, and is not lost if a send fails. |
| 2 | No duplicate messages | A URL that was sent is recorded and not sent again. |
| 3 | Low running cost | Runs on free GitHub Actions and free tiers. |
| 4 | Safe secrets handling | Tokens come from the environment, never from the repo. |

These goals are read from the code and README (inferred ordering).

## Stakeholders

| Role | Expectation |
|------|-------------|
| Owner or fork maintainer | Gets timely Telegram messages. Sets secrets and the schedule. |
| Students or staff who subscribe | Receive only genuinely new notices. |
| Contributors | Need to understand the modules and the state files. |

The README addresses the owner as the person who receives messages. No other
stakeholders are named in the repo.
