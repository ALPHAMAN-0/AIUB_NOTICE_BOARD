# 10. Quality requirements

The quality tree and scenarios describe behaviour the code is written to produce. None of them has
been measured in a live run. The matching requirements are in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> R["Reliability"]
    Q --> F["Functional suitability"]
    Q --> S["Security"]
    Q --> M["Maintainability"]
    R --> QS01["QS-01 timeliness"]
    R --> QS03["QS-03 retry after send failure"]
    R --> QS04["QS-04 outage alert"]
    R --> QS05["QS-05 zero-notice abort"]
    F --> QS02["QS-02 no duplicate message"]
    S --> QS07["QS-07 no secret in repo"]
    M --> QS06["QS-06 classifier fallback"]

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class Q,R,F,S,M c4container
```

ISO 25010 names are used for the characteristics. Maintainability is the one-module-one-job rule:
a new category or message layout is a change to one file.

## Quality scenarios

Each row is source, stimulus and response. The measure column shows a value only where the code or
the workflow states one.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Reliability (timeliness) | A notice is posted between two scheduled runs. The next scheduled run sends it. | Longest wait: 12 hours (21:00 to 09:00 Dhaka), from the cron lines | [FR-02](../05-rtm/README.md#functional-requirements) |
| QS-02 | Functional suitability (correctness) | The same notice appears on the next run. It is not sent again. | URL key in `state/seen.json`; no time measure | [FR-02](../05-rtm/README.md#functional-requirements) |
| QS-03 | Reliability (recovery) | A Telegram send fails for one notice. The notice is not marked seen and is retried on the next run. | Target not defined | [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Reliability (availability) | The site is unreachable for at least 24 hours. One warning is sent, then at most one a day. A recovery message follows. | 24 hours to first alert; one alert per 24 hours | [FR-08](../05-rtm/README.md#functional-requirements) |
| QS-05 | Reliability (robustness) | The site returns a page with no notices. The run exits 1 and state is not changed. The commit step is skipped. | Exit code 1 | [FR-11](../05-rtm/README.md#functional-requirements) |
| QS-06 | Maintainability (fault tolerance of a dependency) | GitHub Models is unavailable or no token is set. Classification uses the keyword rule and delivery continues. | Timeout 20 seconds per call | [FR-04](../05-rtm/README.md#functional-requirements) |
| QS-07 | Security (confidentiality) | A developer commits a token by mistake. | Target not defined; `.gitignore` does not cover `.env` (see [R1](11-risks-and-technical-debt.md)) | [NFR-02](../05-rtm/README.md#non-functional-requirements) |

**Evidence:** `.github/workflows/check-notices.yml`, `src/main.py`, `src/classifier.py`, `src/notifier.py`, `.gitignore`
