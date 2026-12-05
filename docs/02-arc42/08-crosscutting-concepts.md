# 8. Crosscutting concepts

Concepts that apply to more than one module.

## Security and secrets

- Tokens and IDs are read from environment variables only: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `GITHUB_TOKEN`, `AIUB_PROXY`. Source: `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`.
- The proxy is used only for the scrape. Telegram and GitHub Models calls go direct, so the tokens never pass through the proxy. Source: `src/scraper.py` (`_proxies`).
- `.env.example` holds empty placeholders and says that real values belong in GitHub secrets. Source: `.env.example`.
- `.gitignore` covers Python caches, virtual environments and `.DS_Store`. It does not list `.env`. See [R1](11-risks-and-technical-debt.md).
- Secret values are not printed. Error messages from Telegram show the HTTP status and the API description only (`src/notifier.py`).

## Persistence

- State is JSON and plain text under `state/`. Source: `src/main.py`.
- `save_seen` writes sorted URLs and a count. `load_seen` falls back to an empty set if the file is missing or unreadable, and that counts as a first run.
- `write_heartbeat` writes the UTC date (`YYYY-MM-DD`) to `state/last_check.txt`.
- `state/outage.json` holds `since`, `last_attempt` and `last_alert` as ISO timestamps, and exists only during an outage.
- The workflow commits `state/` only when it has changed. It rebases on the default branch before it pushes.

## Error handling

- Scrape: three attempts, with waits of 5 and 15 seconds. The last error is raised. Source: `src/scraper.py`.
- Outage: logged, state left unchanged, exit 0. In `--dry-run`, the same path returns exit 1 and writes nothing. Source: `src/main.py` (`handle_outage`).
- Zero notices parsed: exit 1 and state untouched. This stops a site redesign from overwriting state. Source: `src/main.py`.
- Classifier: any exception falls back to the keyword rule, and a log line is printed. Source: `src/classifier.py`.
- Telegram send: a failure is printed and the notice is not marked seen, so the next run retries it. Source: `src/main.py`, `src/notifier.py`.
- Missing Telegram settings in a real run: exit 2 with a message. Source: `src/main.py`.

## Logging

Plain `print` to standard output, and errors to standard error. No logging framework is used.
Source: `src/main.py`, `src/scraper.py`, `src/classifier.py`.

## Validation and escaping

- Notice title, date, summary and URL are HTML-escaped before they go into the Telegram message. Source: `src/notifier.py` (`_esc`, `html.escape`).
- The model's category must match one of the eight names, ignoring case. Otherwise the keyword rule decides. Source: `src/classifier.py` (`_coerce_category`).
- Config values are checked only for the presence of the Telegram settings.

## Configuration

Settings come from environment variables, from a `.env` file if present, and from command-line
flags (`--dry-run`, `--test`, `--threshold`, `--state-dir`). The flood-guard default is
`DEFAULT_FLOOD_THRESHOLD` in `src/main.py`. The model name is `DEFAULT_MODEL` in `src/classifier.py`.

## Internationalisation

Not applicable: messages and category names are in English. The AIUB page is read as HTML and
parsed with fixed selectors.

## Testing approach

Not applicable to the default branch: `main` has no test files and no test configuration (see
[R6](11-risks-and-technical-debt.md)). Checks are by reading the code and by the manual test mode.

**Evidence:** `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `.env.example`, `.gitignore`
