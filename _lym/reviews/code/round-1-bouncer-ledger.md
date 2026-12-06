---
round: 1
ledger:
  - key: reconcile-skipped-heal-detail-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: reconcile-failed-push-exit-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: merge-in-warning-wiring-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised three `scope` findings, each about a behaviour the removed tier1 steps pinned and no remaining test does.
F1 maps to `reconcile-skipped-heal-detail-untested`, F2 to `reconcile-failed-push-exit-untested`, F3 to `merge-in-warning-wiring-untested`.
None is gating, so the verdict is CONVERGED.
