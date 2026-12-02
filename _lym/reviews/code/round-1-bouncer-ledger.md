---
round: 1
ledger:
  - key: spec-cost-line-lags-split-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: settled-risk-refusal-rows-per-case
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: code-tests-lens-second-pinned-sentence
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-review-lenses
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four LOW consistency findings.
F1 is the spec's `cost_line` definition, F2 the per-refusal `TestCheck` rows, F3 the second pinned `code-tests` sentence, F4 the change description's blast radius.
Each carries a local fix its text already spells out.
None is gating.
