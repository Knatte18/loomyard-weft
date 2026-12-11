---
round: 1
ledger:
  - key: claude-refuses-on-failed-load-with-tenting-off
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: go-hub-notices-propagation-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: livedeps-run-refused-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the review found that the diff makes both changes the board entry asks for, and approved it with three findings.

- `claude-refuses-on-failed-load-with-tenting-off` (F1): `operatorLaunchInTenter` in `internal/claudecli/machine.go` refuses on any failed shuttle config load, which is wider than the board entry's conditional wording.
  The choice between accepting this by ruling and narrowing it belongs to the run's parent.
- `go-hub-notices-propagation-untested` (F2): no test drives `runTest` on a Go hub and checks that the started lines print.
  This is the round's gating finding.
- `livedeps-run-refused-doc-stale` (F3): the `LiveDeps.Run` doc in `internal/hardenshed/live.go` does not match the behaviour on hubs without Go extras.
