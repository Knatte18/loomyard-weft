---
round: 1
ledger:
  - key: switch-account-excluded-satisfies-other-admits
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: account-order-omits-orch-reserve
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
F1 maps to `switch-account-excluded-satisfies-other-admits`: `holdOrchReserve` lets the excluded launched account count as another admitting account in `SwitchAccount`.
F2 maps to `account-order-omits-orch-reserve`: `AccountOrder` does not hold the orch reserve, so its doc and the interface docs misstate it.
Neither gates, so the loop converged.
