---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The Fixer.Await doc names the overrun as a few poll ticks instead of pollFailureLimit-1 ticks, since pollFailureLimit is unexported and an exported interface doc cannot resolve it (await.go:22). The self-check also brought FixVerifyAwait and FixPlanAwait in line, which said \"blocks up to wait\" over the same Await."
  - id: F3
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1** (de76d7e1c, comment corrected in acf5e2af1): `pollFailureRows` in `internal/gatefixer/await_test.go` now takes `failingReads []int` and a `wait` per row, in place of `failingPolls`.
  The two existing rows keep reads 1-4 and 1-5 failing with a wait of 0.
  The new row `ASuccessfulPollResetsTheFailureCount` fails reads 1-4 and 6-9 with a 5s wait and wants no error, StatusRunning and 10 reads.
  Red-checked: with `failures = 0` removed from `await.go`, `TestAwait/ASuccessfulPollResetsTheFailureCount` failed with `await_test.go:344: Await() = <nil>, gatefixer: reed status: i/o timeout; want error false`.
  The line was restored and `git diff` was empty afterwards.
- **F2** (ce2bb1eba, reworded in c7d5303de), fixed differently: `Await`'s doc in `await.go` and the `Fixer.Await` interface doc in `fixer.go` now say "blocks for about wait".
  The interface doc adds that a run of failing polls may carry the wait past wait by a few poll ticks, ending when a poll succeeds or the failure is returned.
  The proposed wording named `pollFailureLimit-1`, which an exported interface doc cannot resolve, since the constant is unexported.
- **F3**: `_lym/landing/summary.md` now names every caller: the row-gate wrap, the implementer's verify fixer, webster's fix-verify and fix-plan waits, and the detached gate runner's card fixer.
  Its Tests section describes the three rows.
  `lym loom validate-description` returned ok. The edit is not committed, since `_lym` belongs to the loop.

`lym gate test ./internal/gatefixer ./internal/websterengine` passed: 1340 passed, 0 failed, 43 skipped.
`lym loom lint-comments --base 6345f472d~1` returned ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: `FixVerifyAwait` and `FixPlanAwait` still said "blocks up to wait" over `gatefixer.Await`. Fixed as proposed (d9c30fe0c).
- fix-proposal, MEDIUM: the new test comment said a 5s wait ends on a successful poll from the sixth on, when the first such poll is the seventh. Fixed as proposed (acf5e2af1).
- fix-proposal, LOW: the `Fixer.Await` doc named the unexported `pollFailureLimit`. Fixed as proposed (c7d5303de).

## Disputed

None.

## Deferred

None.

## Rulings

None.
