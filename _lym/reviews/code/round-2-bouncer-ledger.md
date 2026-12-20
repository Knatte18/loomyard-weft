---
round: 2
ledger:
  - key: written-names-no-byte-bound
    rounds: [1]
    status: resolved
  - key: copyback-git-dir-and-nonregular-paths
    rounds: [1]
    status: resolved
  - key: ignored-writes-unnamed
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dropped-line-and-farm-chunk-bound-untested
    rounds: [1]
    status: resolved
  - key: summary-omits-unrun-listener-lifecycle-test
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-merge-danger-door-two-way
    rounds: [1]
    status: resolved
  - key: deletions-nonregular-failed-listing-unnamed
    rounds: [1]
    status: resolved
  - key: mode-change-not-carried-back
    rounds: [1]
    status: resolved
  - key: stray-line-dedup-by-byte-equality
    rounds: [1]
    status: resolved
  - key: gate-farm-doc-omits-copyback
    rounds: [1]
    status: resolved
  - key: dropped-line-singular-plural
    rounds: [1]
    status: resolved
---

Round 1 raised eleven findings on the farm copy-back path, its documentation and the change description.
Round 2 found nine of them settled, the stray-line one by an accepted rebuttal.

Two remain.
The ignored-writes question was decided by ruling arbiter-r1-9d4a99: accept the bound and state it in `internal/gaterun/doc.go`, `internal/gatecli/farmdoc.go` and `docs/gate-farm.md`. What is left is that text.
The change description, `_lym/landing/summary.md`, still counts three live-farm tier1 flows as passed although no passing call ran them.
