---
round: 1
ledger:
  - key: describe-undo-test-redundant-wording-asserts
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised F1, a NIT: `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit` repeats wording checks that `TestUndoCleanGate` already holds.
The fix narrows the want list to "Never commit".
It is not gating, so the loop converges.
