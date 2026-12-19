---
round: 1
ledger:
  - key: first-bind-wait-still-polls
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: staylinked-counts-undecided-round
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger.

- `first-bind-wait-still-polls` (F1): `awaitState` in `lymnet/testkit/farmkit/farmkit.go` cannot watch a farm directory that does not exist yet, so a first start falls back to the 5 ms poll. The finding names the fix, a watch on the parent until the directory appears.
- `staylinked-counts-undecided-round` (F2): `stayLinked` in `internal/farmlive/peerservice_integration_linux_test.go` returns on the third new round line, before that round's push is decided. The finding names the fix, waiting for one more line and rewording the doc comment. The review notes that no run verified the changed wait still fails the test on a sent push.
