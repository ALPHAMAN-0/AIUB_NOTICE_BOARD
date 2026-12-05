# ADR-0005: Classify with GitHub Models and a keyword fallback

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Each notice needs a category and a one-line summary. The README says the bot must not need a paid API key. The workflow already has a built-in `GITHUB_TOKEN`, and it is granted `models: read`. The model call can fail, and then the bot must still deliver notices.

## Decision
We call the GitHub Models chat API with `GITHUB_TOKEN`, using `openai/gpt-4o-mini` by default, temperature 0 and a JSON response. If there is no token, or the call fails for any reason, we classify with a keyword rule over the title.

## Alternatives Considered
### Alternative 1: Direct call to a paid AI provider
- **Pros**: Choice of model and terms.
- **Cons**: Needs a paid key. Against the README's no-paid-key rule.
- **Why not**: The README rules out paid API keys.

### Alternative 2: Keyword rules only
- **Pros**: No network call. Deterministic.
- **Cons**: No summary. Categories are rough.
- **Why not**: Kept as the fallback, but summaries need a model. (inferred)

## Consequences
### Positive
- No extra secret for classification in Actions.
- Delivery never waits on the model for longer than 20 seconds per call.
### Negative
- The model name and the API version header (`2026-03-10`) are fixed in code.
- The model sees only the title, so summaries are short and sometimes vague.
### Risks
- Provider changes can break the model path. The fallback then takes over silently, apart from a log line.
- Keyword order decides the category when a title matches several rules.
