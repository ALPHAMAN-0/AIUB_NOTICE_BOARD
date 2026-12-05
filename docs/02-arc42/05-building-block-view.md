# 5. Building block view

The bot is one workflow and one job. The job has four modules.

## Level 1: whole system

[C4 Level 2: Container](../03-c4-model/02-container.md) and
[C4 Level 3: Component](../03-c4-model/03-component.md) hold the diagrams. In short, the workflow
starts the orchestrator; the orchestrator calls the scraper, classifier and notifier, and reads and
writes the state files. The workflow commits the state files.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Workflow Schedule | Schedule, manual dispatch, install, run, commit state | `.github/workflows/check-notices.yml` |
| Orchestrator | Load settings, run the flow, dedupe, seed, outage handling, CLI | `src/main.py` |
| Scraper | Fetch the listing with retries, parse notices | `src/scraper.py` |
| Classifier | Category and summary from GitHub Models, keyword fallback | `src/classifier.py` |
| Notifier | Format and send Telegram messages | `src/notifier.py` |
| Dependencies | Minimum versions of the two libraries | `requirements.txt` |
| Environment template | Names of the environment variables, with empty values | `.env.example` |
| State Files | Seen URLs and the daily heartbeat | `state/seen.json`, `state/last_check.txt` |

`state/outage.json` exists only while the site is unreachable. It is written by the orchestrator
and committed by the workflow when it changes.

## Level 2: inside the Notice Check Job

[C4 Level 3](../03-c4-model/03-component.md) draws the four modules. Inside the orchestrator, the
functions are:

| Function | Responsibility | Source path |
|----------|----------------|-------------|
| `load_env_file` | Read a `.env` file at the repo root into the environment, if one exists | `src/main.py` |
| `load_seen` and `save_seen` | Read and write the seen URL set | `src/main.py` |
| `write_heartbeat` | Write today's UTC date to the heartbeat file | `src/main.py` |
| `load_outage` and `handle_outage` | Track an unreachable site and send the outage alert | `src/main.py` |
| `handle_recovery` | Send the recovery message and clear outage state | `src/main.py` |
| `run` | Scrape, seed or notify, save state | `src/main.py` |
| `main` | Parse the CLI flags `--dry-run`, `--test`, `--threshold`, `--state-dir` | `src/main.py` |

## Important interfaces between blocks

- `fetch_notices()` returns a list of `Notice` records (title, date, URL). Source: `src/scraper.py`.
- `classify(title, token)` returns a `(category, summary)` pair. Source: `src/classifier.py`.
- `send_notice`, `send_outage_alert`, `send_recovery`, `send_test` send Telegram messages. Source: `src/notifier.py`.

**Evidence:** `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `.github/workflows/check-notices.yml`, `requirements.txt`, `.env.example`
