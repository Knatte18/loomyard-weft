---
round: 1
ledger:
  - key: auto-compaction-owes-reread-only-after-hold
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: reset-for-fresh-launch-reread-fields-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: adopt-owes-no-reread
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: owed-flag-doc-omits-hook-settle
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: restart-stencil-header-names-old-causes-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: compact-cycle-owe-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, all open.
Two are gating: the auto-compaction path that owes the reread only once the creel hold is taken (F1), and the missing pin on `ResetForFreshLaunch` keeping `RoleRereadOwed` and clearing `RoleRereadOnLaunch` (F2).
The four LOW findings are the adopt path owing no reread (F3), two doc mismatches (F4, F5) and the untested compact-cycle owe (F6).
Each fix text names its exact edit, so all are mechanical.
