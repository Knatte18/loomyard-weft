---
round: 1
ledger:
  - key: watcher-reexec-cuts-dobby-start
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: live-dobby-reported-as-restarted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unbounded-wait-guard-list-misses-dobbywatch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: no-systemd-log-level-misstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reseeded-state-record-loses-cgroup
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: untraced-dobbyengine-doc-edits
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1: the review approved the diff as doing what the board entry asks, with 7 findings open.

The one gating item is the watcher's binary re-exec, which does not wait for the dobby check running on its own goroutine. An exec there can kill a start partway through and lose the check's owed lines and per-absence flags.

The other findings are two LOW design items (a live dobby reported as restarted, a re-seeded state record without its cgroup), three LOW consistency items (the guard's file list, the documented log level, the blast radius) and one NIT on doc edits.
