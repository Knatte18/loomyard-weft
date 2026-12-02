---
round: 1
ledger:
  - key: rebaseline-kept-to-tail-dependency
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: implementer-spec-wide-profile-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-in-flight-run-never-regroups
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings.
F1 maps to `rebaseline-kept-to-tail-dependency`: rebaseline needs a `batcher.UnmetDependency` refusal before the batch-order check, plus a test row.
F2 maps to `implementer-spec-wide-profile-stale`: the implementer spec still calls `wide` a cost profile.
F3 maps to `summary-in-flight-run-never-regroups`: the change description wrongly says an in-flight run never regroups.
Each fix text names its result, so all three are mechanical.
