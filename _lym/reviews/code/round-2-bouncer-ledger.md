---
round: 2
ledger:
  - key: tier0-base-revision-called-fork-point
    rounds: [1]
    status: resolved
  - key: tier0-base-fallback-branches-untested
    rounds: [1]
    status: resolved
  - key: tier0-base-silently-ignored-with-targets
    rounds: [1]
    status: resolved
  - key: gate-test-help-sentence-dropped
    rounds: [1]
    status: resolved
  - key: merge-danger-door-two-way-vs-old-record-reader
    rounds: [1]
    status: resolved
  - key: scope-form-base-label-undocumented
    rounds: [1]
    status: resolved
---

Round 1 opened every key; its one gating item was the missing test coverage for the `--tier0-base` fallback branches.
Round 2 reports each of them resolved and raises nothing new.
