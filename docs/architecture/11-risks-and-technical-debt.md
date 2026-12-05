# 11. Risks and technical debt

| # | Risk or debt | Evidence | Suggested mitigation |
|---|--------------|----------|----------------------|
| R1 | The .env file is not in `.gitignore`, although `.env.example` says it is. A local .env file with real tokens could be committed by a broad `git add`. | `.gitignore`, `.env.example` | Add the .env file name to `.gitignore` and keep `.env.example` tracked. |
| R2 | The notice page layout is fixed in CSS selectors. A redesign returns zero notices and the bot stops reporting. | `src/scraper.py` `parse_notices` | Keep the zero-notice abort. Add a test with a saved HTML sample. |
| R3 | The AIUB site blocks traffic from outside Bangladesh. The job runs on GitHub runners outside Bangladesh, so it may get no notices for long periods. | `README.md`, `src/main.py` | Use the `AIUB_PROXY` secret with a Bangladesh exit, or a self-hosted runner in Bangladesh. |
| R4 | A send that fails after earlier sends in the same run is retried. But `save_seen` runs only after the loop. A crash in the middle of the loop repeats the earlier sends. | `src/main.py` `run` | Save state after each successful send. |
| R5 | If the state push fails (for example, a rebase conflict), the seen set is lost. The next run sends the same notices again. | Workflow `Commit state if changed` step | Add a retry for the push. Alert on a failed state commit. |
| R6 | There are no automated tests. | No test files in the repo | Add unit tests for `parse_notices`, `keyword_classify` and `format_message`, using saved HTML and fixed strings. |
| R7 | Workflow actions are pinned to major version tags (`@v5`, `@v6`), not to commit SHAs. | `.github/workflows/check-notices.yml` | Pin to full commit SHAs and update them on purpose. |
| R8 | The model name and the GitHub Models API version are fixed in code. A change at the provider breaks the AI path, but the keyword fallback still works. | `src/classifier.py` `DEFAULT_MODEL`, `X-GitHub-Api-Version` header | Check the provider's docs when the model stops responding. Log the fallback count. |
| R9 | GitHub disables schedules on public repos after 60 days without activity. The heartbeat commit prevents this, but only while the job keeps committing. | `README.md`, workflow | Watch for failed runs. Keep the heartbeat. |
| R10 | Classification sees only the title, so summaries can be vague. | `src/classifier.py` | Read the notice detail page for better summaries. This adds requests and a parse step. |
| R11 | The seen set grows without limit. It held 184 URLs when this was written. | `state/seen.json` | Not urgent. Prune old URLs once the listing has moved past them. |
| R12 | `state/seen.json` and `state/outage.json` are public, because the repo is public. They hold public notice URLs and outage times only. | Repo visibility, `README.md` | Accept. Do not store anything private in these files. |
