---
round: 1
ledger:
  - key: raddle-spec-example-cites-empty-tapestry-cell
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tokencount-wrapper-comments-omit-jacquard
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three LOW consistency findings:

- F1: the raddle proposal spec's worked example cites a tapestry cost cell that the report now leaves empty.
- F2: tokencount's wrapper scripts name the old default selection.
- F3: the change description's blast radius names less than the diff changes.
