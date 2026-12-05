---
status: accepted
date: 2026-06-19
decision-makers: project maintainers
---

# Use Python with requests and BeautifulSoup

## Context and Problem Statement

The job fetches one static HTML page on a schedule, parses about 20 list items, and calls two
HTTP APIs (GitHub Models and Telegram). It runs on a GitHub-hosted runner. Which language and
libraries should it use?

## Decision Drivers

* The listing is static HTML, so no browser is needed.
* The job is short and runs unattended.
* The dependency list should stay small.

## Considered Options

* Python 3.12 with `requests` and `beautifulsoup4`
* Node.js with a Node HTTP and HTML library
* Headless browser (for example Playwright)

## Decision Outcome

Chosen option: "Python 3.12 with `requests` and `beautifulsoup4`", because it fits a small
script that parses static HTML and makes HTTP calls, and it keeps the repo in one language.

### Consequences

* Good, because the dependency list has two packages (`requirements.txt`).
* Good, because the script runs locally with one command.
* Bad, because the CSS selectors are tied to the AIUB page layout.
* Bad, because Python must be installed to run the code locally.

### Confirmation

`requirements.txt` lists `requests` and `beautifulsoup4`, and `src/scraper.py` imports them.
The workflow sets up Python 3.12 (`.github/workflows/check-notices.yml`). A change of
language would need a new ADR.

## Pros and Cons of the Options

### Node.js with a Node HTTP and HTML library

* Good, because the job model in GitHub Actions is the same.
* Good, because it could share tooling with a web front end, if one existed (inferred).
* Bad, because the repo has no front end and its code is Python throughout (inferred).

### Headless browser (for example Playwright)

* Good, because it handles pages that need JavaScript.
* Bad, because it is heavier to install, slower, and more to maintain (inferred).
* Bad, because the listing is static HTML, so the browser adds nothing (inferred from the README).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`requirements.txt`, `src/scraper.py`, `.github/workflows/check-notices.yml`. Earliest git
evidence: `requirements.txt` was added in commit `2ef8070` on 2026-06-19. The original
reasoning was not recorded; points marked (inferred) are reconstructed.

Dependency minimums are `requests>=2.31` and `beautifulsoup4>=4.12`, so no exact version is
locked. A library upgrade could change parsing behaviour.
