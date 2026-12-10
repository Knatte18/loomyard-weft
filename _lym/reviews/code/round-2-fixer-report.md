---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- **F1** (commit `51ac32cfe`, `internal/loomcli/parentpush_integration_test.go`): I restored every scenario the review lists as flow steps, so no Loosened-Check trailer is needed.
  Each step takes runs of its own through `f.addRun`.
  - `ADroppedLandingUnderANewerOneRefusesUntilRebasedAndARemovedPairIsNotRecordedAgain` sits after the adoption step, with the `c771b88ee` body: `pairteardown.RemovePair` and `requireRefusal("rebase", ...)`. Its runs are `dropped` and `newer`.
  - `ABeamParentsDroppedLandingIsRefusedUntilRebasedAndTheNextIsPushedThroughTheBeamsOwnTarget` replaces the beam step.
    Before the existing push through the beam's target, it now drops a member's landing under a plain commit and requires ``requireRefusal("rebase", "`lym fabric push` in ")``.
  - The origin-only hand-over is now two rows: `APassHandsOver…`, which existed already, and `SettleRefusedHandsOverALandedBeamRunTakenOverOnOriginAlone`.
  - `ADroppedRunOwnedElsewhereIsResetAndHandedOver` uses `f.setOwners` with `Beam` and `Takeover`. Its run is `moved`.
  - The test's doc comment names the restored scenarios.
  - In `_lym/landing/summary.md`, "What changes" lists the restored scenarios.
    Design decisions now lists only the three scenarios still dropped: the removed landing commit, the beam parent held back whole, and the older tip pushed past a run owned elsewhere.
    It credits `TestDecideParentPush` with all three; the self-check's consistency and proposal lenses confirmed a row for each.
  - Gate: `TestParentPush_FlowOverOneHub` passed with all 14 steps green.
  - Red check: one gate run with three breaks in `internal/runpusher/parent.go`, filtered to the four restored steps. Each failed on its own break:
    - `droppedRefusal`'s "rebase" changed to "rebaze": the dropped-under-newer step failed at lines 400 and 413, and the beam step at line 508, each on the way forward lacking "rebase".
    - `dropLanding`'s owed hand-over removed: the dropped-run-owned-elsewhere step failed at line 557 ("stat the pair of moved = <nil>").
    - `settleLandingOwedElsewhere`'s owed hand-over removed: the SettleRefused row failed at line 543 ("stat the pair of retaken = <nil>").

    Every break was restored, and `git status` was clean before the commit and after.
    One assertion was never seen failing; see Deferred.
- **F2** (`_lym/landing/summary.md`, Measurements): I took two calls of `lym gate test --wait --host local --no-carry --tier 1 ./internal/loomcli -- -count=1 -v` at `51ac32cfe`, which is the branch's last commit.
  - Before the first call, `lym gate status` showed another worktree's tier0 run in the other slot; before the second, no slot was held.
  - The After column is now 31.7 and 24.1 s for the package, 0.95 and 0.79 s for `TestHubEvents_WritingVerbsRecordOneEventEach`, and 20.7 and 14.5 s for the parent push flow, with 2,298 tests discovered.
  - The commit sentence names `51ac32cfe`.
  - "Run alone on this machine" became wording that gives each call's slot and load conditions.
  - The two "predate" lines are deleted. The before figures are kept as taken.
  - The paragraph after the table now says the package figures overstate the change, since only the before calls shared the machine with a tier2 run.
  - Both after logs show no pusher killed after a patience; the only patience kill is the stand-in `sleep 60` of the cleanup's own test.
  - `lym loom validate-description` passes.

## Self-check

- fix-code-correctness, LOW: the "removed pair is not recorded again" assertion was never seen failing. Disposition: deferred (see Deferred).
- fix-code-consistency: no findings.
- fix-proposal, LOW: the Measurements load figure "19 to 20" misread the `uptime` readings. Disposition: fixed. It now reads "the one-minute load read 18.5 to 19.5 around both".
- fix-proposal, LOW: "the branch's final commit, `51ac32cfe`" would go stale if a later commit lands. Disposition: disputed, `premise false`: no commit followed `51ac32cfe` this round, and `git log --oneline -1` shows it as HEAD with a clean tree.

## Disputed

- Self-check fix-proposal LOW on "final commit": `premise false`, since `51ac32cfe` is HEAD and no later commit was made.

## Deferred

- Self-check fix-code-correctness LOW: the `landings` assertion after `RemovePair` in `ADroppedLandingUnderANewerOneRefusesUntilRebasedAndARemovedPairIsNotRecordedAgain` is not red-checked.
  - The body is restored verbatim from `c771b88ee`, as the review's fix asks.
  - I broke `prepareParent`'s `entry.Dropped[run] != ""` skip (`internal/runpusher/parent.go:189`), and then also its `!past` skip. The step still passed both times.
  - A landing recorded again is dropped again in the same pass by `dropLandedElsewhere` (`internal/runpusher/parent.go:336`), since origin still holds its work under another commit. So the end state the flow can observe does not change.
  - Two things would close this, and the parent decides which:
    - accept that the flow pins the end state alone;
    - add a `runpusher` test, outside this finding's location, that drives `prepareParent` over a fake `Parent` and asserts that `RecordLanding` is not reached for a dropped run.

## Rulings

None reached this round.
