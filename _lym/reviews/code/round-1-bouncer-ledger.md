---
round: 1
ledger:
  - key: battencli-not-restructured
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: fabriccli-verb-runs-not-folded
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: unwired-pair-remove-check-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: study-outcome-names-only-battencli-open
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: anchor-test-docs-describe-shared-hub
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: remove-scenario-doc-contradicts-shared-copy
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: description-cost-figures-unsourced
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: scenario-headers-say-one-hub
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened eight keys.

- The larger gap is scope. `internal/battencli` got only two catch-up tests moved onto one template, and the fold of repeated verb runs is built in `internal/fabriccli` only by two dropped hub-restore runs. The description explains neither.
- The one design finding is a dropped exit-0 check of `lym fabric remove` on a pair after `unwire --apply`.
- The rest are text that no longer matches the change: the study outcome and its index entry, test headers and doc comments, and unsourced cost figures in the description.

The study outcome wording depends on how the two scope keys are settled.
