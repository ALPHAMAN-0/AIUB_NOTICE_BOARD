# 11. Risks and technical debt

Ordered by impact, highest first. Only items found in the code, the workflow or the repo settings are
listed.

| # | Risk or debt | Impact | Evidence | Suggested mitigation |
|---|--------------|--------|----------|----------------------|
| R1 | `.gitignore` does not list `.env`, although `.env.example` says it is git-ignored. A local `.env` with real tokens could be committed by a broad `git add`. | High: a leaked bot token lets anyone send messages through the bot | `.gitignore`, `.env.example`, `src/main.py` (`load_env_file`) | Add `.env` to `.gitignore`. Keep `.env.example` tracked. |
| R2 | The scraper depends on fixed CSS selectors. A page redesign returns zero notices and the bot stops reporting. | High: silent loss of notices | `src/scraper.py` (`parse_notices`) | Keep the zero-notice abort. Add a test with a saved HTML sample. |
| R3 | The AIUB site blocks traffic from outside Bangladesh. GitHub's runners are outside Bangladesh, so the job may get no notices for long periods. | High: no notices during an outage | `README.md`, `src/main.py` | Use the `AIUB_PROXY` secret with a Bangladesh exit, or a self-hosted runner in Bangladesh. |
| R4 | The seen set is saved only after the whole loop of sends. If the job stops in the middle (for example, a runner timeout), notices already sent are sent again on the next run. | Medium: duplicate messages | `src/main.py` (`run`) | Save the seen set after each successful send. |
| R5 | If the state push fails (for example, a rebase conflict), the state update is lost. The next run sends the same notices again. | Medium: duplicate messages | `.github/workflows/check-notices.yml` (`Commit state if changed`) | Retry the push. Alert on a failed state commit. |
| R6 | There are no automated tests on the default branch. The repo has no test files and no test configuration. | Medium: changes to the parser or the message format are not checked | Repository file list at `5d9c48e` | Add unit tests for `parse_notices`, `keyword_classify` and `format_message`, using saved HTML and fixed strings. |
| R7 | Workflow actions are pinned to major version tags (`@v5`, `@v6`), not to commit SHAs. | Low to medium: a changed tag runs new code with the repo's secrets | `.github/workflows/check-notices.yml` | Pin to full commit SHAs and update them on purpose. |
| R8 | The model name and the GitHub Models API version are fixed in code. A provider change breaks the AI path, but the keyword fallback still works. | Low: summaries stop, categories become rough | `src/classifier.py` (`DEFAULT_MODEL`, `X-GitHub-Api-Version`) | Check the provider's documentation when the model stops responding. Count the fallbacks in the log. |
| R9 | GitHub disables schedules on public repos after 60 days without activity. The daily heartbeat commit prevents this, but only while the job keeps committing. | Medium: the bot stops silently | `README.md`, `.github/workflows/check-notices.yml` | Watch for failed or missing runs. Keep the heartbeat. |
| R10 | Classification sees only the title, so summaries can be vague. | Low | `src/classifier.py` | Read the notice detail page for better summaries. This adds requests and a parse step. |
| R11 | The seen set grows without limit. It held 184 URLs at `5d9c48e`. | Low | `state/seen.json` (`count`) | Not urgent. Prune old URLs once the listing has moved past them. |
| R12 | `state/seen.json` and `state/outage.json` are public, because the repo is public. They hold public notice URLs and outage times only. | Low | Repo visibility, `README.md` | Accept. Do not store anything private in these files. |

**Evidence:** `.gitignore`, `.env.example`, `src/main.py`, `src/scraper.py`, `src/classifier.py`, `src/notifier.py`, `.github/workflows/check-notices.yml`, `state/seen.json`, `README.md`
