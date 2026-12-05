---
status: accepted
date: 2026-06-19
decision-makers: project maintainers
---

# Deliver notices via Telegram Bot API

## Context and Problem Statement

The owner wants a message on the phone for each new notice, and the bot has no server. The
README says each notice arrives as its own message, and the owner is warned when the site is
down. Which channel should deliver the messages?

## Decision Drivers

* Messages must reach a phone quickly.
* Delivery must work without a server and without cost.
* Notice text must not break the message layout.

## Considered Options

* Telegram Bot API (`sendMessage`)
* Email over SMTP
* GitHub issues or notifications

## Decision Outcome

Chosen option: "Telegram Bot API", because it is free, needs only a bot token and a chat ID,
and sends one message per notice straight to the owner's phone.

### Consequences

* Good, because it is free. The owner opens the bot, presses Start, and gets messages.
* Good, because message text is HTML-escaped, so notice titles cannot break the layout (`src/notifier.py`).
* Bad, because each owner needs their own bot and chat ID. The repo is not multi-user.
* Bad, because the bot token is a secret. If it leaks, anyone can send messages through the bot. It is kept only in GitHub Actions secrets.

### Confirmation

`src/notifier.py` calls `https://api.telegram.org/bot{token}/sendMessage` with HTML parse mode
and `link_preview_options.is_disabled` set to true. The token and chat ID are read from the
environment variables `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`.

## Pros and Cons of the Options

### Email over SMTP

* Good, because it is widely available.
* Bad, because it needs an SMTP account and an app password, and it is slower to notice (inferred).

### GitHub issues or notifications

* Good, because it uses the same platform as the code.
* Bad, because notifications are less direct on a phone, and issues would be public (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/notifier.py`, `.env.example`, `README.md`. Earliest git evidence: `src/notifier.py` was
added in commit `2ef8070` on 2026-06-19. The original reasoning was not recorded; points marked
(inferred) are reconstructed.
