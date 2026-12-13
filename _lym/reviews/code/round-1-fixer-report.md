---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed text ends \"the next board pull realigns it\", which the code does not promise: a dirty board skips the next pull too, and a board past a folded read tip keeps the ordinary replay. The message ends \"a later board pull tries again\" instead."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The proposed rev-list with --exclude before --all, and --reflog, fails on correct code: --exclude does not reach reflogs, and in the second two-repository clone the board's HEAD reflog holds the commit the weft branch was cut from, which the expiry keeps because a ref reaches it. The assertion instead excuses only what refs/heads/<weft branch> reaches, so a stray ref or a reflog holding any other replaced commit fails it."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## Changes

- F1, F9 (`internal/fabricengine/broadsquash_test.go`): `TestLoadConfig_ReadsTheBoltSquashSwitch` is gone.
  `squashBoardFlow` asserts the switch off at its start and on after its last check.
  The expiry loop excuses a replaced commit only when the weft branch reaches it.
- F2: an empty commit carries the two `Loosened-Check` trailers, in the three-field trailer format.
- F4 (`internal/fabriccore/boltsquash.go`, its test, the `Bolt.Squash` doc comment): a failed or skipped closing pull says the squash is pushed and the board has not realigned.
- F5 (`internal/dobbyengine/boltsquash.go`): a failed state write still records the event and the log line, then returns the error.
  No test added, as the finding is no coverage gap.
- F6, F10 (`internal/dobbyengine/boltsquash.go`, `doc.go`): the outcome and day comments match the code.
- F7 (`pattern/PATTERN-bolt-squash.md`): the divergence sentence is the proposed one.
- F11 (`pattern/PATTERN-fabric-boundary.md`, and the same sentence in the header of `internal/fabricengine/housekeeping.go`).

Red checks, each restored afterwards:

- `TestBoltSquash_FoldsOriginAndRealignsBothClones`, both layouts:
  a template default of true failed "the shipped template: BoltSquash = true";
  a wrong yaml tag failed "the hub's fabric config: BoltSquash = false";
  a stray tag on the last replaced commit failed the expiry loop.
- `TestBoltSquashRule/ALandedPushIsSquashedWhateverTheClosingPullAnswers`: with the wrapping removed, it got the bare "boom".

The last gate run over `internal/fabriccore`, `internal/dobbyengine`, `internal/fabricengine` and `cmd/lym` in tier1 passed.
The comment lint is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW, F4 message promises a realign: fixed with my own wording, merged with the same finding of fix-code-consistency.
- fix-proposal, LOW, `BoltSquashState.DoneDay` names no start day: fixed.
- fix-code-consistency, LOW, `Bolt.Squash` doc comment stale after F4: fixed.
- fix-code-consistency, LOW, F4 message promises a realign: fixed with my own wording, as above.
- fix-code-consistency, unchecked set, `internal/dobbyengine/doc.go`: read it, and fixed the F10 twin found there.

## Disputed

None.

## Deferred

None.

## Rulings

None.
