# 8. Crosscutting concepts

## Security and secrets

- Tokens are read from environment variables only: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `GITHUB_TOKEN`, `AIUB_PROXY`. Source: `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`.
- The proxy is used only for the scrape. Telegram and GitHub Models calls go direct. Source: `src/scraper.py`.
- `.env.example` holds empty placeholders and explains that real values belong in GitHub secrets. Source: `.env.example`.
- The repo's `.gitignore` covers Python caches, virtual environments and `.DS_Store`. It does not list the .env file. See [section 11](11-risks-and-technical-debt.md).
- A scan of the repo for common token and key patterns found only placeholder text in documentation (`user:pass@host` examples).

## Persistence

- State is JSON and plain text under `state/`. Source: `src/main.py`.
- `save_seen` writes sorted URLs and a count. `load_seen` falls back to an empty set when the file is missing or unreadable.
- The heartbeat is a UTC date string.
- The workflow commits `state/` only when it has changed. It rebases on the default branch before pushing.

## Error handling

- Scrape: up to three attempts with waits of 5 and 15 seconds. The last error is raised. Source: `src/scraper.py`.
- Outage: logged and treated as a skip, exit 0. Source: `src/main.py` `handle_outage`.
- Zero notices parsed: exit 1, state untouched. This stops a site redesign from overwriting state. Source: `src/main.py`.
- Classifier: any exception falls back to the keyword rule. Source: `src/classifier.py`.
- Telegram send: a failure is logged and the notice is retried on the next run. Source: `src/main.py`, `src/notifier.py`.
- Missing Telegram settings in a real run: exit 2 with a message. Source: `src/main.py`.

## Logging

Plain `print` to standard output, and errors to standard error. No logging
framework is used. Source: `src/main.py`, `src/scraper.py`, `src/classifier.py`.

## Validation and escaping

- Notice title, date, summary and URL are HTML-escaped before they go into the Telegram message. Source: `src/notifier.py`.
- The model's category must match one of the eight names. Otherwise the keyword rule decides. Source: `src/classifier.py` `_coerce_category`.
- Config values are not validated beyond the presence check for Telegram settings.

## Internationalisation

Not applicable: messages and category names are in English. The AIUB source
page is read as HTML and parsed with fixed selectors.

## Configuration

Settings come from environment variables, from `.env` if present, and from
command-line flags (`--dry-run`, `--test`, `--threshold`, `--state-dir`). The
flood threshold default is `DEFAULT_FLOOD_THRESHOLD` in `src/main.py`.
