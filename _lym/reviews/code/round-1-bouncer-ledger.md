---
round: 1
ledger:
  - key: judge-ends-unreturned-window-open
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: checked-at-read-after-scan
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: snapshot-retake-keeps-old-window
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none carried from an earlier round.
The unreturned-judge window gap (F1) is MEDIUM scope and needs a new record field, so its fix is design-wrong.
The clean re-check's clock read after the scan (F2) and the snapshot retake keeping the old window and halt (F3) are LOW design findings with local fixes.
No gating finding is open, so the loop converges.
