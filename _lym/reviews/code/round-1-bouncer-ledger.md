---
round: 1
ledger:
  - key: git-call-halving-bar-unmet
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: after-figures-not-from-reviewed-tree
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: finalize-merge-onto-owed-tip-unasserted
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: dropped-start-over-existing-status
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unrun-tier2-tests-not-named
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: lint-tiers-clean-tree-pass-dropped-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: liveness-replace-unguarded
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: relaunch-seed-leaks-into-reset-row
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: follow-off-resume-from-test-written-state
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-parked-run-tests-header
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised ten findings, all open.

The blocking one is the done-when bar: git calls per tier run fall by about a fifth, not by half, and settling that needs the parent's ruling.

The other MEDIUM findings are of two kinds. The change description has after figures from an older tree and does not name the unrun tier2 tests. The merged flows lost two assertions: Finalize's merge onto an owed tip, and the start over an existing status file.

The LOW and NIT findings are local corrections in test code and in the description.
