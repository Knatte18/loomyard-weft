---
round: 1
ledger:
  - key: kept-dir-missing-from-clean-exempt-list
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding, F1, mapped to `kept-dir-missing-from-clean-exempt-list`.
The fix adds `shedrun.KeptDirRel()` to `runStateExemptRels` and extends any test pinning that list.
