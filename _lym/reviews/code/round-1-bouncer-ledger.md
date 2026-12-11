---
round: 1
ledger:
  - key: dotnet-hub-inert-paths-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gatecore-exacttreeonly-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: expected-item-1-parent-hold-unrecorded
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised three MEDIUM findings and no gating ones. Two are stale docs that contradict the new inert carry for Finalize: `docs/dotnet-hub.md` and the gatecore comments. The third is a decision for the run's parent about Goal item 1, holding the parent still during a Finalize gate. The fixer makes no code change for that one.
