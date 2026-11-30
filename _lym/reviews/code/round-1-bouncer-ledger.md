---
round: 1
ledger:
  - key: tier0-base-revision-called-fork-point
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: tier0-base-fallback-branches-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tier0-base-silently-ignored-with-targets
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-test-help-sentence-dropped
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: merge-danger-door-two-way-vs-old-record-reader
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: scope-form-base-label-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.
The gating item is the missing test coverage for the `--tier0-base` fallback branches.
The rest are wording, help-text, notice and change-description corrections.
