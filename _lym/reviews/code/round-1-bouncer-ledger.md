---
round: 1
ledger:
  - key: written-names-no-byte-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: copyback-git-dir-and-nonregular-paths
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: ignored-writes-unnamed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: dropped-line-and-farm-chunk-bound-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-omits-unrun-listener-lifecycle-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: deletions-nonregular-failed-listing-unnamed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: mode-change-not-carried-back
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stray-line-dedup-by-byte-equality
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-omits-copyback
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dropped-line-singular-plural
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The open work centres on the farm copy-back path: the bound on the names a result carries, the safety of writing farm-named paths into the worktree, what a run drops without naming it, and missing tests of the dropped-files line and the farm-side chunk refusals.
The change description and `docs/gate-farm.md` also need to agree with the diff.
The ignored-writes question is a decision for the run's parent.
