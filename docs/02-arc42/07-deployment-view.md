# 7. Deployment view

The bot runs only on GitHub Actions, or on a developer machine for local runs. There is no server,
no Dockerfile and no hosting platform. The [C4 deployment diagram](../03-c4-model/05-deployment.md)
shows the two places.

## Production: GitHub Actions

| Item | Value | Source |
|------|-------|--------|
| Workflow file | `.github/workflows/check-notices.yml` | repo |
| Name | AIUB Notice Check | workflow file |
| Runner | `ubuntu-latest` | workflow file |
| Python | 3.12 with pip cache | workflow file |
| Schedule (UTC cron) | `0 3`, `0 7`, `0 11`, `0 15` daily, which is 09:00, 13:00, 17:00 and 21:00 Asia/Dhaka | workflow file |
| Manual trigger | `workflow_dispatch` with `mode` set to `run` (default) or `test` | workflow file |
| Concurrency | One run at a time. Overlapping runs queue, and none is cancelled | workflow file |
| Permissions | `contents: write` (state commits), `models: read` (GitHub Models) | workflow file |

Steps: check out the repo, set up Python 3.12, run `pip install -r requirements.txt`, then either
send the test message (mode `test`) or run `python src/main.py`, then commit `state/` if it changed.
The commit step uses `git pull --rebase` before `git push`, and it is skipped if the run step fails.

The gap from 21:00 to 09:00 Dhaka time is 12 hours. The other gaps are 4 hours.

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Production (scheduled) | GitHub Actions, with repo secrets |
| Manual | Actions tab, "Run workflow", with mode `run` or `test` |
| Local | A developer machine with a Python virtual environment |

## Secrets and variables

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `TELEGRAM_BOT_TOKEN` | Authenticates the Telegram calls | Yes, for real runs and test mode |
| `TELEGRAM_CHAT_ID` | The recipient chat | Yes, for real runs and test mode |
| `GITHUB_TOKEN` | Authenticates the GitHub Models calls. Provided by GitHub Actions; for a local run, it can come from `gh auth token` | No: without it, the keyword rule classifies |
| `AIUB_PROXY` | Proxy URL used only for the scrape | No |

Names come from `.env.example` and from `src/main.py`, `src/scraper.py`, `src/classifier.py`
and `src/notifier.py`. Values are never stored in the repo.

## Build and run

Documented in `README.md` and not run for this documentation:

```
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python src/main.py --test
python src/main.py --dry-run
python src/main.py
```

For local runs, `src/main.py` reads a file named `.env` at the repo root if it exists. The repo does
not contain that file, and `.gitignore` does not list it (see [R1](11-risks-and-technical-debt.md)).

**Evidence:** `.github/workflows/check-notices.yml`, `README.md`, `.env.example`, `src/main.py`, `requirements.txt`
