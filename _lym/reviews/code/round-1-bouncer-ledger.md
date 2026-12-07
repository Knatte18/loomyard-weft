---
round: 1
ledger:
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1): the `**Blast radius:**` line in `_lym/landing/summary.md` names `autonomyengine`,
while the diff also changes the triage wording outside it.
The review proposes the replacement word `autonomy`.
It is not gating, and the loop converged.
