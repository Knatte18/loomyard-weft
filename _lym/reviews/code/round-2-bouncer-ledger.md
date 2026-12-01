---
round: 2
ledger:
  - key: duplicate-lym-prefix-constant
    rounds: [1]
    status: resolved
  - key: narrowed-read-drops-named-run
    rounds: [1]
    status: resolved
  - key: full-read-conditions-untested
    rounds: [1]
    status: resolved
  - key: repo-handle-reuse-deferred
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: cost-not-profiled
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: board-entries-read-twice
    rounds: [1]
    status: resolved
  - key: watch-take-forgets-untested
    rounds: [1]
    status: resolved
  - key: loop-changed-wiring-untested
    rounds: [1]
    status: resolved
  - key: listing-equality-tautological
    rounds: [1]
    status: resolved
  - key: merge-listing-append-untested
    rounds: [1]
    status: resolved
  - key: all-doc-omits-hibernate
    rounds: [1]
    status: resolved
---
Round 1 raised eleven findings; round 2 resolved nine of them, with answers in the review's `prior` list.
Two stay open, both decision-class and held by the parent: `repo-handle-reuse-deferred` and `cost-not-profiled`.
The loop has no gating finding left.
