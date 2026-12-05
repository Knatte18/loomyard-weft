---
round: 1
ledger:
  - key: stale-park-comments-name-only-operator
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised one finding (F1): two Go comments in `internal/boardengine` still say only the operator changes a park.
The review gives the replacement text, so the fix is local.
