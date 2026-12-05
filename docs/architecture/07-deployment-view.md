# 7. Deployment view

## Production: GitHub Actions

| Item | Value | Source |
|------|-------|--------|
| Workflow file | `.github/workflows/check-notices.yml` | repo |
| Name | AIUB Notice Check | workflow file |
| Runner | `ubuntu-latest` | workflow file |
| Python | 3.12 with pip cache | workflow file |
| Schedule (UTC cron) | `0 3`, `0 7`, `0 11`, `0 15` daily, which is 09:00, 13:00, 17:00 and 21:00 Dhaka time | workflow file |
| Manual trigger | `workflow_dispatch` with `mode` set to `run` or `test` | workflow file |
| Concurrency | One run at a time. Overlapping runs queue. | workflow file |
| Permissions | `contents: write`, `models: read` | workflow file |

Steps: checkout, set up Python, `pip install -r requirements.txt`, then either
the test message (mode `test`) or `python src/main.py`, then commit `state/` if it
changed.

The gap from 21:00 to 09:00 Dhaka time is 12 hours. The other gaps are 4 hours.

## Secrets and variables

| Name | Where it is set | Used for |
|------|-----------------|----------|
| `TELEGRAM_BOT_TOKEN` | GitHub Actions secret, or local environment | Telegram calls |
| `TELEGRAM_CHAT_ID` | GitHub Actions secret, or local environment | Telegram recipient |
| `AIUB_PROXY` | GitHub Actions secret (optional), or local environment | Scrape only |
| `GITHUB_TOKEN` | Provided by GitHub Actions. Set locally with `gh auth token` (optional). | GitHub Models calls |

Names are listed in `.env.example`. Values are never stored in the repo.

## Local run

```
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python src/main.py --test
python src/main.py --dry-run
python src/main.py
```

Source: `README.md`, `CLAUDE.md`. For local runs, `src/main.py` reads a file named
.env at the repo root if it exists. That file is not in the repo.

## Containers and hosting

Not applicable: there is no Dockerfile, no hosting platform and no server. The
job runs only on GitHub Actions or on a developer machine.
