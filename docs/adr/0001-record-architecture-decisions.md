# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The bot's design choices (state in git, Telegram delivery, outage handling) are spread across the README, the workflow file and the code comments. A new contributor cannot see why each choice was made. The repo had no decision log when these docs were written.

## Decision
We record architecture decisions as ADRs in `docs/adr/`, in the Nygard format. Each record has a number, a status and the context and consequences of the choice.

## Alternatives Considered
### Alternative 1: Keep decisions only in the README
- **Pros**: One file. Nothing new to maintain.
- **Cons**: The README mixes user setup with design reasons. Old reasons get lost when the README changes.
- **Why not**: The README does not hold the reasons behind design choices. (inferred)

### Alternative 2: Use a wiki
- **Pros**: Easy editing in a browser.
- **Cons**: Separate from the code. Changes do not go through pull requests.
- **Why not**: The docs-as-code rule keeps docs in the same pull request as the code. (inferred)

## Consequences
### Positive
- Decisions are versioned with the code.
- A new decision is a new file. Old ones are not edited.
### Negative
- Extra files to keep up to date.
### Risks
- Records can go stale if the code changes without a new ADR.
