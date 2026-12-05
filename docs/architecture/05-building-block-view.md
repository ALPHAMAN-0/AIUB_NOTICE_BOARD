# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    Workflow["GitHub Actions workflow"] --> Main["Orchestrator src/main.py"]
    Main --> Scraper["Scraper src/scraper.py"]
    Main --> Classifier["Classifier src/classifier.py"]
    Main --> Notifier["Notifier src/notifier.py"]
    Main --> State["State files in state folder"]
    Workflow --> State
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Workflow | Schedule, manual dispatch, install, run, commit state | `.github/workflows/check-notices.yml` |
| Orchestrator | Load settings, run flow, dedup, seed, outage handling, CLI | `src/main.py` |
| Scraper | Fetch the listing with retries, parse notices | `src/scraper.py` |
| Classifier | Category and summary from GitHub Models, keyword fallback | `src/classifier.py` |
| Notifier | Format and send Telegram messages | `src/notifier.py` |
| Dependencies | Pinned minimums for the two libraries | `requirements.txt` |
| Env template | Lists the environment variable names | `.env.example` |
| State | Seen URLs, daily heartbeat | `state/seen.json`, `state/last_check.txt` |

The outage file, state/outage.json, is created only during an outage. It is not in the repo.

## Level 2: orchestrator internals

The repo is small, so only `src/main.py` is broken down further.

| Function | Responsibility | Source path |
|----------|----------------|-------------|
| `load_env_file` | Read a local `.env` file into the environment, if one exists | `src/main.py` |
| `load_seen` and `save_seen` | Read and write the seen URL set | `src/main.py` |
| `write_heartbeat` | Write today's UTC date to the heartbeat file | `src/main.py` |
| `handle_outage` | Track an unreachable site and send the outage alert | `src/main.py` |
| `handle_recovery` | Send the recovery message and clear outage state | `src/main.py` |
| `run` | Scrape, seed or notify, save state | `src/main.py` |
| `main` | Parse CLI flags (`--dry-run`, `--test`, `--threshold`, `--state-dir`) | `src/main.py` |

Source of truth for this table: `src/main.py`.
