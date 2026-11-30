---
round: 1
ledger:
  - key: advanced-trigger-exit-code-arms-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: bug-fix-missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: exits-read-lost-on-failing-tick
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: move-snapshot-paths-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: closed-exit-channel-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-before-figure-without-after
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: nextwait-doc-names-event-only
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: exit-wake-floor-unasserted
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 found the diff doing what the board entry asks: the loop wakes on a spawned pass's exit and plans the next pass when the run moved on.
The open items are test coverage of that wake, one path that loses an exit read on a failing tick, the missing `Root-Cause:` trailer and wording.
