---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit `08769adaa`: rewrote the `brokerKeepWarmCap` comment in `internal/creelcli/smoke_broker_test.go` as the review proposed.
- F2, commit `08769adaa`: added a `Loosened-Check:` trailer for the tented call window for each of the broker, git-shim and merge-task tests.
  - The review's unverified point was whether an empty commit passes the commit checks.
    The trailers went on the F1 commit; the later empty commit `c6251d0a6` was accepted.
  - The merge test's derivation differs from the review's hook-and-commit one:
    one gated call waits on the start answer and then on the join, each bounded by the cap (`internal/shuttleengine/brokered.go:265`).
- F2, commit `c6251d0a6` (from the self-check): restates the three causes, since pushed history is not rewritten.

No test assertion was added or changed, so no red-check applied.
`lym gate test --guards ./internal/creelcli` passed before `08769adaa`.
`c6251d0a6` changes no file.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM (the broker test's trailer has no cause that stands alone): fixed, commit `c6251d0a6`.
- fix-proposal, LOW (two trailers state 30 s as needed, though it is a chosen value): fixed, commit `c6251d0a6`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
