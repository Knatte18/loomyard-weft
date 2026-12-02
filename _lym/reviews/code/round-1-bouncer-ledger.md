---
round: 1
ledger:
  - key: boardengine-no-pair-test-asserts-text
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unreadable-detach-marker-judged-in-engine
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: narrow-warp-junction-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with no prior ledger.
It raised three LOW findings, F1 to F3, each with a local fix the finding text already spells out.
None is gating, so the loop has converged.
