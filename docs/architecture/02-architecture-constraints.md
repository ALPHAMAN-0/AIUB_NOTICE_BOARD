# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Python 3.12 is the runtime used by the workflow. | `.github/workflows/check-notices.yml` |
| Dependencies are `requests` (2.31 or later) and `beautifulsoup4` (4.12 or later). | `requirements.txt` |
| The job runs on `ubuntu-latest` GitHub-hosted runners. | `.github/workflows/check-notices.yml` |
| State is stored as files in the repo. There is no database. | `src/main.py`, `state/` |
| The AIUB page must be static HTML. Parsing uses fixed CSS selectors. | `src/scraper.py` |
| The AI model is reached with the workflow's built-in `GITHUB_TOKEN`. No other AI key is used. | `src/classifier.py`, `README.md` |
| The AIUB site often blocks traffic from outside Bangladesh, which includes GitHub runners. | `README.md`, `src/main.py` |

## Organisational and cost constraints

| Constraint | Source |
|------------|--------|
| The bot must be free to run. It has no server and no paid API keys. | `README.md` |
| Scheduled runs depend on public-repo Actions minutes. The repo must stay public to keep them free. | `README.md` |
| GitHub disables schedules on public repos after 60 days of inactivity. A daily heartbeat commit prevents this. | `README.md`, `src/main.py` |

## Conventions

| Convention | Source |
|------------|--------|
| Sibling modules are imported by bare name, for example `import classifier`. | `src/main.py` |
| Environment variables are read with `os.environ`. A local `.env` file is loaded if present. | `src/main.py`, `.env.example` |
| Secrets are never written in code. Placeholders go in `.env.example`. | `.env.example` |
| Exit codes: 0 for success or a silent skip, 1 to abort, 2 for missing settings. | `src/main.py` |
