# 2. Architecture constraints

Constraints the bot must respect. Each one is visible in a file in the repo.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Python 3.12 is the runtime. | `.github/workflows/check-notices.yml` sets `python-version: '3.12'`. |
| Dependencies are `requests>=2.31` and `beautifulsoup4>=4.12`. | `requirements.txt`. No exact versions are locked. |
| The job runs on `ubuntu-latest`, a GitHub-hosted runner. | `.github/workflows/check-notices.yml`. |
| State is stored as files in the repo. There is no database. | `src/main.py`, `state/`. |
| The AIUB page must be static HTML. Parsing uses fixed CSS selectors (`div.notification`, `h2.title`, `.date-custom`). | `src/scraper.py`. |
| The model is reached with the workflow's built-in `GITHUB_TOKEN`. No other AI key is used. | `src/classifier.py`, `.github/workflows/check-notices.yml` (`models: read`). |
| The AIUB site often blocks traffic from outside Bangladesh, which includes GitHub's runners. | `README.md`, `src/main.py` (`handle_outage`). |

## Organisational and cost constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The bot must be free to run. It has no server and no paid API keys. | `README.md`. |
| Scheduled runs use public-repo Actions minutes. The repo must stay public to keep them free. | `README.md`. |
| GitHub disables schedules on public repos after 60 days of inactivity. A daily heartbeat commit prevents this, as long as the job keeps committing. | `README.md`, `src/main.py` (`write_heartbeat`). |

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| Sibling modules are imported by bare name (`import classifier`, `from scraper import fetch_notices`). | `src/main.py`. |
| Environment variables are read with `os.environ`. A `.env` file at the repo root is loaded if present. | `src/main.py` (`load_env_file`), `.env.example`. |
| Secrets are never written in code. Placeholders go in `.env.example`. | `.env.example`. |
| Exit codes: 0 for success or a silent skip, 1 to abort (zero notices, or an outage in `--dry-run`), 2 for missing Telegram settings. | `src/main.py`. |
| Commit messages for state changes end with `[skip ci]`. | `.github/workflows/check-notices.yml`. |

**Evidence:** `.github/workflows/check-notices.yml`, `requirements.txt`, `src/main.py`, `src/scraper.py`, `src/classifier.py`, `.env.example`, `README.md`
