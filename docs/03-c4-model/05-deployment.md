# C4 deployment diagram: where the bot runs

This supplementary diagram shows where the containers run in production, and how a developer runs
the job locally. Production is GitHub Actions only: there is no server and no hosting platform.

```mermaid
flowchart TB
    subgraph gh ["GitHub repository [Deployment node: git hosting]"]
        wfI["<b>Workflow Schedule</b><br/>[Container: check-notices.yml]"]
        stI[("<b>State Files</b><br/>[Container: state/ folder]")]
    end
    subgraph runner ["GitHub-hosted runner [Deployment node: ubuntu-latest, Python 3.12]"]
        jobI["<b>Notice Check Job</b><br/>[Container: src/main.py]"]
    end
    subgraph dev ["Developer machine [Deployment node: local run, optional]"]
        devI["<b>Notice Check Job</b><br/>[Container: src/main.py, reads .env]"]
    end
    wfI -->|"Starts the job using<br/>[GitHub Actions]"| jobI
    jobI -->|"Writes state through the workflow using<br/>[git push]"| stI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class wfI,stI,jobI,devI c4container
    style gh fill:none,stroke:#444444
    style runner fill:none,stroke:#444444
    style dev fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| GitHub repository | Deployment node | Git hosting | Holds the code, the workflow and the `state/` files |
| GitHub-hosted runner | Deployment node | `ubuntu-latest`, Python 3.12 with pip cache | Runs the job for each schedule or manual start |
| Developer machine | Deployment node | Python venv | Optional local run with `--dry-run`, `--test` or a real run |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Workflow Schedule | Notice Check Job | Starts the job | GitHub Actions |
| Notice Check Job | State Files | The workflow commits `state/` when it changed | git push |
| Developer machine job | State Files (local copy) | A local run reads and writes the local `state/` folder unless `--state-dir` is used | JSON files |

## Notes

* Secrets for production are GitHub Actions secrets: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, and optionally `AIUB_PROXY`. `GITHUB_TOKEN` is supplied by GitHub.
* For a local run, `src/main.py` reads a file named `.env` at the repo root if it exists. The repo does not contain one.
* The schedule runs at four UTC times (`0 3`, `0 7`, `0 11`, `0 15`).

**Evidence:** `.github/workflows/check-notices.yml`, `README.md`, `.env.example`, `src/main.py`
