---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- **F1** (commit `25dc08605`): the first line of the `dismissalGap` docstring in `internal/shuttleengine/wait.go`
  and the `liveness_every_n_polls` comment in `template.yaml` now say the gap spaces two confirmations
  with no caret move between them.
  `wait.go` stays at 1914 lines.
- **F2** (commit `73e5446a0`): removed the two-key row, the `twice` helper and the `failKey` field from
  `TestStartup_GateNeverClearsUntilWindowExpires`, and `keyTimesReed`'s `failKey` from `fakes_test.go`.
  Both engines' `TrustDismissSequence` return exactly one key.
  The commit carries a `Loosened-Check` line for the removed row.
- **F3** (commit `73e5446a0`): renamed `sent` to `accepted` and `wantSent` to `wantAccepted` in
  `TestRunner_AcceptStartupGate`, with the failure message to match.
- **Self-check finding** (commit `b8fed86d9`): reworded the docstring and the `testtiming:keep` line of
  `TestStartup_GateNeverClearsUntilWindowExpires`.

No test was added and no assertion changed, apart from the row F2 removed, so there was nothing to red-check.
Each commit followed a green `lym gate test --guards ./internal/shuttleengine`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the gap test's comments still said "at most one play per dismissal gap": fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
