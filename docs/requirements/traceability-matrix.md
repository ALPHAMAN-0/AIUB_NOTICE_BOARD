# Requirements traceability matrix

Last updated: 2026-12-05

## 1. Sources and legend

Requirements come from `README.md` and from the code. No issues or separate
requirement documents exist in the repo. Each requirement's source says which.
Where the source is `Inferred from code`, the requirement describes what the code
does, not a stated need.

Status legend:

- `Implemented`: the code does what the requirement says, as far as static reading shows.
- `Partial`: the code covers part of the requirement, or a documented claim is not met.
- `Not implemented`: described but missing in the code. (None found.)
- `Unverified`: cannot be decided by reading the code. For example, a cost or a provider policy.

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Read the AIUB notices listing and extract title, date and detail-page URL for each notice. | README.md | [§5](../architecture/05-building-block-view.md) | `src/scraper.py` | None (no automated test) | Implemented |
| FR-02 | Notify only for notices whose URL is not in the seen set. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-store-state-as-json-files-in-git.md) | `src/main.py`, `state/seen.json` | None (no automated test) | Implemented |
| FR-03 | On the first run, or when more than 15 new URLs appear, record notices as seen without sending messages. | README.md | [§6](../architecture/06-runtime-view.md) | `src/main.py` | None (no automated test) | Implemented |
| FR-04 | Assign one of eight categories and a one-line summary with GitHub Models. Use a keyword rule when no token is set or the call fails. | README.md | [§4](../architecture/04-solution-strategy.md), [ADR-0005](../adr/0005-classify-with-github-models-and-keyword-fallback.md) | `src/classifier.py` | None (no automated test) | Implemented |
| FR-05 | Send one Telegram message per new notice, showing category, title, date, summary and a link. | README.md | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-deliver-notices-via-telegram-bot-api.md) | `src/notifier.py` | None (no automated test) | Implemented |
| FR-06 | Send one test Telegram message on demand. | README.md | [§6](../architecture/06-runtime-view.md) | `src/main.py`, `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| FR-07 | Dry-run: parse and classify, print results, send nothing and write nothing. | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `src/main.py` | None (no automated test) | Implemented |
| FR-08 | Track a site outage, warn the owner after 24 hours (at most daily), and confirm recovery. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-skip-run-and-alert-on-site-outage.md) | `src/main.py`, `src/notifier.py` | None (no automated test) | Implemented |
| FR-09 | Persist seen URLs and the daily heartbeat, and commit them back to the repo when they change. | README.md | [§7](../architecture/07-deployment-view.md), [ADR-0003](../adr/0003-store-state-as-json-files-in-git.md) | `src/main.py`, `.github/workflows/check-notices.yml`, `state/last_check.txt` | None (no automated test) | Implemented |
| FR-10 | Run four times a day at 09:00, 13:00, 17:00 and 21:00 Dhaka time, and allow a manual run in `run` or `test` mode. | README.md | [§7](../architecture/07-deployment-view.md) | `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| FR-11 | When zero notices are parsed, exit non-zero and leave state unchanged. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `src/main.py`, `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| NFR-01 | Retry the scrape up to three times, waiting 5 and 15 seconds between attempts. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/scraper.py` | None (no automated test) | Implemented |
| NFR-02 | Keep tokens out of the repo. Read them from the environment or GitHub secrets, and give placeholders in `.env.example`. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-deliver-notices-via-telegram-bot-api.md) | `.env.example`, `src/main.py`, `.github/workflows/check-notices.yml` | None (no automated test) | Partial |
| NFR-03 | Queue overlapping workflow runs instead of cancelling them. | Inferred from code | [§7](../architecture/07-deployment-view.md) | `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| NFR-04 | Retry a notice on the next run if its send failed. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `src/main.py` | None (no automated test) | Implemented |
| NFR-05 | Escape notice text in Telegram messages, and turn link previews off. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/notifier.py` | None (no automated test) | Implemented |
| NFR-06 | Route only the scrape through an optional proxy (`AIUB_PROXY`). Telegram and GitHub Models calls stay direct. | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `src/scraper.py`, `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| NFR-07 | Run at no cost, with no server and no paid API key. | README.md | [§2](../architecture/02-architecture-constraints.md), [ADR-0005](../adr/0005-classify-with-github-models-and-keyword-fallback.md) | `.github/workflows/check-notices.yml`, `requirements.txt` | None (no automated test) | Unverified |

NFR-02 is `Partial` because `.gitignore` does not list `.env`. `.env.example`
says it does. See [risk R1](../architecture/11-risks-and-technical-debt.md).

NFR-07 is `Unverified` because free-tier limits and GitHub's policy on public
repo minutes cannot be checked from the code.

## 3. Coverage summary

- Requirements: 18 (11 functional, 7 non-functional).
- With automated tests: 0. The repo has no test files.
- Implemented: 16. Partial: 1 (NFR-02). Unverified: 1 (NFR-07). Not implemented: 0.
- Partial or not implemented: 1.

## 4. Gaps

Requirements without automated tests: all 18.

Documented but not met in code:

- `.env` is described as git-ignored in `.env.example`. `.gitignore` does not list it (NFR-02).

Missing from the code but expected by a reader: none found.

Requirements that need a live run to confirm: FR-08 (outage alert timing), FR-10
(schedule firing), NFR-07 (cost).
