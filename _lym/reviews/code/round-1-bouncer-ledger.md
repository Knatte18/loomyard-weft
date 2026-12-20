---
round: 1
ledger:
  - key: summary-left-as-is-omits-boardwrite-and-farm-tests
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding, F1.
The `## Left as they are` section of `_lym/landing/summary.md` does not name `TestViewBoard_AppliesEachWriteKind` or `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds`.
The review gives the fix: widen the section's last bullet to name both.
