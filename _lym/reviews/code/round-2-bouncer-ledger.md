---
round: 2
ledger:
  - key: heddle-store-changes-deferred-no-owner
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: resolved
  - key: help-text-two-render-orders
    rounds: [1]
    status: resolved
  - key: legacy-entry-condition-lost-on-takeover
    rounds: [1]
    status: resolved
  - key: orch-only-workaround-placement-conflict
    rounds: [1]
    status: resolved
---

Round 2 resolved F2 to F5: the blast radius reads `agents`, the help text names both render orders, a taken-over legacy entry keeps its condition, and the orch-only workaround wording is placed.
F1 is carried as F6, now a `consistency` fix: replace line 3 of the change description as the ruling asked.
No finding in the ledger is gating.
