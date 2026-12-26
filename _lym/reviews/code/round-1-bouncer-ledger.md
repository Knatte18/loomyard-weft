---
round: 1
ledger:
  - key: kept-off-runs-local-after-failed-restore
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: assets-outside-obj-refuses-for-good
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unreadable-lock-or-assets-unpins-call
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: restore-time-bound-not-named
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-restore-repeats-per-tier
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: assets-touch-hides-edit-during-restore
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-omits-refused-finalize-call
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: envconfig-doc-omits-workload-switch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmserve-doc-omits-nuget-audit
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the reviewer found that the diff makes all four changes the board entry asks for, with nothing outside that scope.
The open findings cluster on what happens around a failed or ineffective restore in the farm placement path: which calls are refused, whether the refusal's way forward works, and how the restore result is detected, bounded and kept.
The rest are three places where documentation disagrees with the change.
