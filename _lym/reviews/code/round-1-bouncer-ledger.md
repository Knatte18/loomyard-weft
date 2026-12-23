---
round: 1
ledger:
  - key: pushes-off-failed-done-mark-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: failed-landed-path-read-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: three-finalize-refusals-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: owner-check-transient-class-loosened
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: unused-shared-fixture-content
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-names-in-stand-in-rows
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed the landing test cut, by reading only; no test was run.
It found three gaps left by deleted tests (a failed done mark with pushes off, a failed read of the landed paths, three Finalize refusals), one transient-class assertion loosened in the owner checks, unused content in the new shared fixture file, and stale names in a rewritten stand-in row.
Each finding states its own local fix in tests or docs, so all are mechanical.
The review notes that the added assertions for the first two gaps were read, not run, as able to fail.
