---
round: 1
ledger:
  - key: batch-gate-pause-dirty-false-blame
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: detach-discard-seam-listings-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised two MEDIUM findings; the review approved the diff with both standing.

- `batch-gate-pause-dirty-false-blame` (F1): the gate wrapper in `internal/landingshed/finalize_batch.go` discards only after `verify` returns, while `Verify` can stop the command at a pause, resume, and find that command's own changes as a dirty tree. The dirty result is then bisected and can fail a queued run that did nothing wrong. The case was derived by reading.
- `detach-discard-seam-listings-missing` (F2): the new `DetachDeps.Discard` seam is absent from the envkit fixture in `internal/testkit/envkit/envkit.go` and from `intentionallyNil` in `internal/battencli/rig_test.go`.

No test ran in the round 1 review because no farm was connected.
