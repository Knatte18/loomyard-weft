---
round: 1
ledger:
  - key: first-hub-home-counts-unplaced-entries
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: plan-log-names-undecided-anchor
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two findings; no earlier ledger exists.
F1 (`first-hub-home-counts-unplaced-entries`) says `firstHubHome` in `internal/kwinplace/planner.go` counts every places entry as a desktop the `next` mode already counted to.
That is wrong for the prime's entry, entries placed under `same`, and entries whose window has closed.
Its fix changes the `Request` contract and `StandInAnchor`'s inputs, so it needs a fresh review.
F2 (`plan-log-names-undecided-anchor`) is a local log correction in `placeLocked`.
