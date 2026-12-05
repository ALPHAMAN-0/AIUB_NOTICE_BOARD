# Requirements Traceability Matrix

Requirements come from `README.md` and from the code. The repo has no issues and no separate
requirement documents. Each row's Source column says which. Rows marked `Inferred from code`
describe what the code does, not a stated need. Traced against the default branch at commit
`5d9c48e` (2026-12-05), on 2026-12-06.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Read the AIUB notices listing and extract title, date and detail-page URL for each notice. | README.md | [arc42 §5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `src/scraper.py` | None (no automated test) | Implemented |
| FR-02 | Notify only for notices whose URL is not in the seen set. | README.md | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-store-state-as-json-files-in-git.md) | `src/main.py`, `state/seen.json` | None (no automated test) | Implemented |
| FR-03 | On the first run, or when more than 15 new URLs appear, record notices as seen without sending messages. | README.md | [arc42 §6](../02-arc42/06-runtime-view.md) | `src/main.py` | None (no automated test) | Implemented |
| FR-04 | Assign one of eight categories and a one-line summary with GitHub Models. Use a keyword rule when no token is set or the call fails. | README.md | [arc42 §4](../02-arc42/04-solution-strategy.md), [ADR-0005](../04-adr/0005-classify-with-github-models-and-keyword-fallback.md) | `src/classifier.py` | None (no automated test) | Implemented |
| FR-05 | Send one Telegram message per new notice, showing category, title, date, summary and a link. | README.md | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-deliver-notices-via-telegram-bot-api.md) | `src/notifier.py` | None (no automated test) | Implemented |
| FR-06 | Send one test Telegram message on demand. | README.md | [arc42 §6](../02-arc42/06-runtime-view.md) | `src/main.py`, `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| FR-07 | Dry-run: parse and classify, print results, send nothing and write nothing. | README.md | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/main.py` | None (no automated test) | Implemented |
| FR-08 | Track a site outage, warn the owner after 24 hours (at most daily), and confirm recovery. | README.md | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-skip-run-and-alert-on-site-outage.md) | `src/main.py`, `src/notifier.py` | None (no automated test) | Implemented |
| FR-09 | Persist seen URLs and the daily heartbeat, and commit them back to the repo when they change. | README.md | [arc42 §7](../02-arc42/07-deployment-view.md), [ADR-0003](../04-adr/0003-store-state-as-json-files-in-git.md) | `src/main.py`, `.github/workflows/check-notices.yml`, `state/last_check.txt` | None (no automated test) | Implemented |
| FR-10 | Run four times a day at 09:00, 13:00, 17:00 and 21:00 Dhaka time, and allow a manual run in `run` or `test` mode. | README.md | [arc42 §7](../02-arc42/07-deployment-view.md), [ADR-0007](../04-adr/0007-run-the-check-on-github-actions-schedule.md) | `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| FR-11 | When zero notices are parsed, exit non-zero and leave state unchanged. | README.md | [arc42 §8](../02-arc42/08-crosscutting-concepts.md), [arc42 §10](../02-arc42/10-quality-requirements.md) | `src/main.py`, `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| FR-12 | When the site cannot be fetched after all retries, skip the run with exit 0 and leave the seen set unchanged. | README.md | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-skip-run-and-alert-on-site-outage.md) | `src/main.py` (`handle_outage`) | None (no automated test) | Implemented |
| FR-13 | Refuse a real run when `TELEGRAM_BOT_TOKEN` or `TELEGRAM_CHAT_ID` is missing, with exit 2 and a message. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/main.py` (`run`, `main`) | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Retry the scrape up to three times, waiting 5 and 15 seconds between attempts. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/scraper.py` | None (no automated test) | Implemented |
| NFR-02 | Keep tokens out of the repo. Read them from the environment or GitHub secrets, and give placeholders in `.env.example`. | README.md | [arc42 §8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-deliver-notices-via-telegram-bot-api.md) | `.env.example`, `src/main.py`, `.github/workflows/check-notices.yml` | None (no automated test) | Partial |
| NFR-03 | Queue overlapping workflow runs instead of cancelling them. | Inferred from code | [arc42 §7](../02-arc42/07-deployment-view.md), [ADR-0007](../04-adr/0007-run-the-check-on-github-actions-schedule.md) | `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| NFR-04 | Retry a notice on the next run if its send failed. | Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md) | `src/main.py` | None (no automated test) | Implemented |
| NFR-05 | Escape notice text in Telegram messages, and turn link previews off. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/notifier.py` | None (no automated test) | Implemented |
| NFR-06 | Route only the scrape through an optional proxy (`AIUB_PROXY`). Telegram and GitHub Models calls stay direct. | README.md | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/scraper.py`, `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |
| NFR-07 | Run at no cost, with no server and no paid API key. | README.md | [arc42 §2](../02-arc42/02-architecture-constraints.md), [ADR-0005](../04-adr/0005-classify-with-github-models-and-keyword-fallback.md) | `.github/workflows/check-notices.yml`, `requirements.txt` | None (no automated test) | Unverified |
| NFR-08 | Make at least one state commit a day while the job runs, so the scheduled workflow stays active on a public repo. | README.md | [arc42 §2](../02-arc42/02-architecture-constraints.md), [ADR-0003](../04-adr/0003-store-state-as-json-files-in-git.md) | `src/main.py` (`write_heartbeat`, `handle_outage`), `.github/workflows/check-notices.yml` | None (no automated test) | Implemented |

NFR-02 is `Partial` because `.gitignore` does not list `.env`, although `.env.example` says it is
git-ignored. See [R1](../02-arc42/11-risks-and-technical-debt.md).

NFR-07 is `Unverified` because free-tier limits and GitHub's policy on public-repo minutes cannot be
checked from the code.

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 21 (13 FR, 8 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 19 / 1 / 0 / 1 / 0 |

Added in this revision: FR-12, FR-13 and NFR-08. No ID was renumbered or reused.

## Gaps

- **No automated test on the default branch:** all 21 requirements. The repo has no test files on `main`.
  An offline test suite exists on the remote branch `origin/security-audit-fixes`; it is not on the
  default branch, so this matrix does not count it.
- **Documented but not met in code:** `.env` is described as git-ignored in `.env.example`, but
  `.gitignore` does not list it (NFR-02).
- **Needs a live run to confirm:** FR-08 (outage alert timing), FR-10 (schedule firing), NFR-07 (cost),
  NFR-08 (GitHub's 60-day rule for schedules).
- **Stated but not in code:** none found.
