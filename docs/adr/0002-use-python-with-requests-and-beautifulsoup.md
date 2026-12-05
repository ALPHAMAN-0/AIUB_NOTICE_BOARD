# ADR-0002: Use Python with requests and BeautifulSoup

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The job fetches one static HTML page on a schedule, parses about 20 list items, and calls two HTTP APIs. It runs on a GitHub-hosted runner. The dependencies are listed in `requirements.txt`, and the workflow sets up Python 3.12. The code is split across four modules in `src/`.

## Decision
We use Python 3.12 with `requests` for HTTP and `beautifulsoup4` for HTML parsing. We do not use a web framework or a browser.

## Alternatives Considered
### Alternative 1: Node.js with a Node HTTP and HTML library
- **Pros**: Same job model in Actions. Could share tooling with a web front end.
- **Cons**: No front end here. The repo's code is Python throughout.
- **Why not**: The repo does not say. (inferred) The choice matches the single-language code.

### Alternative 2: Headless browser (for example Playwright)
- **Pros**: Handles pages that need JavaScript.
- **Cons**: Heavier install, slower runs, more to maintain.
- **Why not**: The README says the listing is static HTML. A browser is not needed. (inferred)

## Consequences
### Positive
- Small dependency list (two packages).
- Simple code that can be run locally with one command.
### Negative
- The CSS selectors are tied to the AIUB page layout.
- Python is needed to run the code locally.
### Risks
- A library upgrade changes parsing behaviour. Pinned minimums are loose (`>=`), so no exact version is locked.
