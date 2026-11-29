---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The fix keyed the refusal on HEAD not being an ancestor of parentMergeTip's tip with one owed-push way forward. parentMergeTip also returns the upstream tip for a local parent ahead by a hand commit or diverged (internal/landingshed/parentalign.go:259-273), where no failed-push record exists, so the record adds a third way forward for those commits and states that the row calls parentMergeTip with takeOwedLocal off, as Parent-Align does (parentalign.go:148)."
  - id: F3
    disposition: fixed
---

# Round 2 fixer-report

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- F1 (fixed): D6 now names the resume pass's channel.
  The dobby's `spawnPass` child `lym batten run <slug>` gets a hidden `--resume-parked` flag beside `--continue-pass` and `--no-reopen`.
  The flag sets `Park` aside in batten's act check (`runAside`) and is passed through `childStartArgs` to the inner `lym loom start`, where it sets `Park` aside in `refuseRestart`'s act check (`hubRunVerdict`).
  Both verbs admit the flag only when the parent's dobby state names the run, read through `dobbyengine.ReadState`.
  The resume bullet now says the dobby spawns the pass with `--resume-parked`.
  Unverified fact settled: batten reaches the inner loom verb through `childStartArgs` (`internal/battencli/wire.go:510`), which runs `lym loom start --no-wait`, and that verb's act check is `refuseRestart` (`internal/loomcli/start.go:546`, `:628`).
  The D6 Tier1 criteria now include the flagged resume reaching D5 step 3 and D3's merge, the unflagged run being refused, and a flagged pass the dobby state does not name, or a hand `lym loom start` with the flag, being refused.
  The Constraints' refusal list gains the `--resume-parked` refusal.
- F2 (fixed differently):
  1. The merge Constraint fact now cites the rows "a fast-forward moves HEAD and stages nothing" and "merge.ff=false does not suppress a fast-forward" of `internal/gitrepo/merge_integration_test.go`.
     It says the merge-in fast-forwards a HEAD that is an ancestor of the merged tip.
  2. D5 step 3 calls `parentMergeTip` with `takeOwedLocal` off and refuses when B's HEAD is no ancestor of the tip.
     The Stuck has three ways forward: B's own commits are moved off B's branch; an owed landing tip gets the way forward `fabricengine.FailedPushWayForward` words from its record; any other commit the local parent holds and its upstream lacks is pushed to the upstream or moved off the parent.
     The proposal named only the owed-push way forward.
     A hand commit or a diverged parent also yields the upstream tip (`internal/landingshed/parentalign.go:259-273`) and has no failed-push record, so that way forward alone could not be carried out.
     The D3 Bound now rests on the ancestor check, the Constraints' refusal list names the new fork-point Stuck, and the D5 table criterion gains rows for the owed-tip and hand-commit cases, driven at Ahead-Await too.
  3. D5 step 4 starts the capture as Drift-Baseline does: a detached child left running under the capture lock, or in process when breakaway is refused.
     The row waits for the lock to read free, as Drift-Await does, before it reads the capture record.
     A re-entry that finds a capture holding the lock waits on it and starts no other.
     The D5 criterion gains that re-entry case.
- F3 (fixed): D6's Bound counts against `beam.max_runs` the dobby's runs whose entry carries `ahead_of` or whose `boardengine.Dependencies.Pending` lists a dependency.
  It counts each plan-ahead start a pass admits before the pass weighs the next.
  D1's held-case criterion gains the case where plan-ahead starts without `ahead_of` fill the count.

## Self-check

- fix-consistency, LOW: D3 reaches the new merge Stuck with no criterion. Fixed: the D5 table criterion now drives the merge's Stuck rows at Ahead-Await too.
- fix-claims, MEDIUM: the owed-push way forward has no record for a hand commit on the local parent. Merged with the fix-proposal MEDIUM and the fix-way-forward MEDIUM. Fixed: D5 step 3 gained a third way forward and states `takeOwedLocal` off.
- fix-claims, MEDIUM: "set nothing aside" contradicts the `ShedPause` aside of both verbs. Fixed: the sentence now says neither sets `Park` aside.
- fix-claims, LOW: the capture is not always a detached child. Fixed: step 4 names the in-process case when breakaway is refused.
- fix-proposal, MEDIUM: duplicate of the fix-claims MEDIUM on the third kind of commit. Fixed as above.
- fix-proposal, LOW: the Pending clause counts an ordinary run whose `depends_on` gained a slug mid-run, which the record then called a plan-ahead run. Fixed: the Bound now calls these counted runs and says that such a run is counted, which only holds starts back.
- fix-way-forward, MEDIUM: duplicate of the fix-claims MEDIUM, adding the unstated `takeOwedLocal` value. Fixed as above.
- fix-way-forward, LOW: a hand `lym loom start --resume-parked` bypasses the park refusal. Fixed: the inner `lym loom start` applies the same dobby-state check, and a criterion covers the hand run.

## Disputed

None.

## Deferred

None.

## Rulings

None.
