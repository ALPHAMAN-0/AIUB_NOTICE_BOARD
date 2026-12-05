---
status: accepted
date: 2026-06-19
decision-makers: project maintainers
---

# Classify with GitHub Models and a keyword fallback

## Context and Problem Statement

Each notice needs a category and a one-line summary. The README says the bot must not need a
paid API key. The workflow already has a built-in `GITHUB_TOKEN` with `models: read`. The model
call can fail, and delivery must still happen when it does. How should notices be classified?

## Decision Drivers

* No paid API key.
* Summaries need a language model.
* Delivery must not depend on the model.

## Considered Options

* GitHub Models chat API with `GITHUB_TOKEN`, plus a keyword fallback
* Direct call to a paid AI provider
* Keyword rules only

## Decision Outcome

Chosen option: "GitHub Models chat API with `GITHUB_TOKEN`, plus a keyword fallback", because it
gives summaries with no extra secret, and the keyword rule keeps delivery working when the
model is not available.

### Consequences

* Good, because no extra secret is needed for classification in Actions.
* Good, because delivery never waits on the model for longer than 20 seconds per call.
* Bad, because the model name (`openai/gpt-4o-mini`) and the API version header (`2026-03-10`) are fixed in code.
* Bad, because the model sees only the title, so summaries are short and sometimes vague.

### Confirmation

`src/classifier.py` posts to the GitHub Models endpoint with `temperature` 0 and a JSON response
format. If there is no token, or the call raises any exception, `classify` returns the keyword
result. `_coerce_category` accepts the model's category only when it matches one of the eight
names.

## Pros and Cons of the Options

### Direct call to a paid AI provider

* Good, because it gives a choice of model and terms.
* Bad, because it needs a paid key, which the README rules out.

### Keyword rules only

* Good, because there is no network call, and the result is deterministic.
* Bad, because there is no summary, and categories are rough.
* Note: kept as the fallback, because summaries need a model (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/classifier.py`, `.github/workflows/check-notices.yml` (`models: read`), `README.md`.
Earliest git evidence: `src/classifier.py` was added in commit `2ef8070` on 2026-06-19, and the
`models: read` permission was added with the workflow in `bd7205e` on 2026-06-19. The original
reasoning was not recorded; points marked (inferred) are reconstructed.

Risks: a provider change can break the model path. The fallback then takes over, with only a
log line. Keyword order decides the category when a title matches several rules.
