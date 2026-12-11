---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The line is split and the call closes on it only when no run judged the code, as proposed. The run's mark is not read from the run's whole log as proposed: a budget re-run's log joins the first run's (internal/gatecli/budget.go), so a re-run that lost its binary would have hidden a real first-run failure. The mark is a tierResult field set by the attempt that gave the run its failure."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The hold is asserted by try-locking the hold file, not by pruning: a prune also removes the aged source index, which would make the reuse rows build again. A row pair in internal/gatecli covers the notice of runInvocations and of the copies path beside the proposed RunAttempt row."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: `gateslot` now has a per-run notice (`PrebuiltLostNoticeLine`, `FindPrebuiltLostNotice`) and a closing line (`PrebuiltLostLine`, `FindPrebuiltLost`).
  `unjudgedRuns` closes a call with the latter only when no failed run judged the code, and a lost run stops no `--stop-on-fail` call.
  The unverified farm relay holds: a farm run's output goes through the counter, which passes non-JSON lines into the run's log (`internal/gatecli/farmattempt.go`, `internal/gatecli/counters.go`).
- F2: a store-wide lock beside the store serialises taking a hold with removing an entry; the hold's retry loop is gone.
  The unverified Windows fact holds: gofrs/flock v0.8.1 opens through `os.OpenFile`, and Go's `syscall.Open` on Windows shares read and write only, never delete.
- F3: `gaterun.RemoveUnheldPrebuilt` is the farm trim's removal of a prebuilt binary, and the trim lists no hold file.
- F4: `fixerRun.run` records the head after every session that charged a turn.
- F5: tests of the hold on the fresh-build and reuse paths, and of the notice in `RunAttempt`, `runInvocations` and the copies path.
  The unverified test setup: `attempt_integration_test.go` already builds an attempt with a `BuildRoot`; the new row needs no `StoreDir`.
- F6: the fresh-build path publishes the binary once more when a prune took it before the hold. No test: the race has no seam.
- F7: the copies path prints and logs the notice.
- F8, F9: the doc comments and help texts list the lost binary.

Commits: `fbe778ce5` (F1, F2, F3, F6, F9), `1bcac22f8` (F5, F7), `9599cfd35` (F4), `204d53205` (F8), `6199e85ca` (self-check).

Red checks, each failing with its code broken and then restored:

- `TestUnjudgedRunsClosingLineAndStopsCall/ALostBinary`: empty closing line.
- `TestTrimRemovesEveryKindOfItem`: the held binary was removed.
- `TestPrebuildLymKeyedBySource`: the binary was not held on either path.
- `TestRunAttempt/AFailedCommandThatLostThePrebuiltBinaryNotesIt`: no notice.
- `TestTierRun_PrebuildsLymOnceAndNotesItsLoss` (renamed from `TestRunTierCopies_PrebuildsLymOnceWhenATestMayUseIt`): no notice in the loss rows, and no mark on the result.
- `TestFinalize_GateAndFixer`, the new timed-out-turn row: the halt named `t2..f1`.
- `TestBudgetJudgment`, the two lost-binary re-run rows: the wrong mark in each.

`ALostBinaryBesideAFailure` passed under its break, since that break counted the lost run as judged; it guards the opposite mistake.

## Self-check

- fix-code-correctness, MEDIUM, budget re-run's notice marking the first run as unjudged: fixed.
- fix-proposal, MEDIUM, the same defect: fixed.
- fix-code-consistency, LOW, `internal/loomshed/verifygate.go` list of unjudged results: fixed.
- fix-code-consistency, LOW, `internal/landingshed/doc.go` list: fixed.
- fix-code-consistency, LOW, `--stop-on-fail` paragraph in `internal/gatecli/doc.go` and the field comment in `cli.go`: fixed.
- fix-code-consistency, LOW, `internal/gateslot/doc.go` omits the closing line: fixed.
- fix-code-consistency, LOW, a held binary can leave the farm caches over the trim's target: fixed-differently.
  The trim's comment and `farmserve/doc.go` now state it; choosing a replacement item was not added, since a farm trim runs only while no run holds slots.

## Disputed

None.

## Deferred

None.

## Rulings

None.
