---
round: 1
ledger:
  - key: package-60s-budget-unshown-after-cut
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-contradicts-itself-on-cap-margin
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (an amendment review) raised two findings. F1 is the missing after-cut timing of the internal/creelcli package against its 60 s budget. The only figure on the current tree is over budget, though it was taken under heavy foreign CPU load. F2 is a stale line in the change description about the 3 s keep-warm cap's measured margin. Neither finding has recurred, because this is the first round.
