# ADR-0004: Deliver notices via Telegram Bot API

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The owner wants a message on the phone for each new notice. The bot must send messages without a server. The README says each notice arrives as its own message, and that the owner should get a warning when the site is down. `src/notifier.py` calls the Telegram `sendMessage` method.

## Decision
We send notices with the Telegram Bot API, using a bot token and a chat ID, in HTML parse mode with link previews turned off.

## Alternatives Considered
### Alternative 1: Email over SMTP
- **Pros**: Widely available.
- **Cons**: Needs an SMTP account and an app password. Email is slower to notice.
- **Why not**: The repo does not say. (inferred)

### Alternative 2: GitHub issues or notifications
- **Pros**: Uses the same platform.
- **Cons**: Notifications are less direct on a phone. Issues would be public.
- **Why not**: The repo does not say. (inferred)

## Consequences
### Positive
- Free. The owner opens the bot, presses Start, and gets messages.
- Message text is HTML-escaped, so notice titles cannot break the layout.
### Negative
- Each owner needs a bot and a chat ID. The repo is not multi-user.
### Risks
- The bot token is a secret. If it leaks, anyone can send messages to the bot. It is stored only in secrets.
