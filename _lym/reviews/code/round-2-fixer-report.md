---
dispositions:
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Code fix, round 2

## Changes

- F13 (commit `8cf3297af`): `report` in `internal/gatecli/run.go` takes the skip line's host from a new `tierResult.toolSkipHost` method in `internal/gatecli/farmroute.go`,
  and `runEnd.toolSkipped`'s comment is one line.
  `run.go` holds 999 lines.
- F14 (commit `930280fe7`): in `internal/gatecli/tierrun.go`, `toolSkipsHere` and `failedHere` share one declaration,
  and the comments of `rerunWait` and `slicePressure` are joined.
  `tierrun.go` holds 1064 lines, its ratchet entry.

No test was added or changed, so none was red-checked.
`lym gate test ./internal/gatecli ./cmd/lym` passed on the tree both commits hold, the file-length guard included.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
