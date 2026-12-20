```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch the diff adds or changes in `internal/runpusher/newdeps_conditions_integration_test.go`. The flow is correct as written. One finding: on the shared hub, one step's rule now depends on an earlier reset that no step checks.

**Branches and cases run**

- **Shared setup (lines 53–66).** `CopyHub`, `AddPair` and `ResolveWorktree` all fail through `t.Fatalf`. `codeBranch` is read once with `gitkit.CurrentBranch` on the pair worktree, which is the same call `recordCodeRefusal` makes (line 34). So `ClearPushFailure(h.Path, RepoCode, codeBranch)` builds the same `failedPushPath` key as `RecordPushFailure`. Correct.
- **Moved `PauseHolds` checks (lines 59–64).** `NewDeps` sets `PauseHolds` only from `t.Pair` or `t.Kind` (`run.go:204-212`), never from hub state. One check before the steps is the same as one per step. Correct.
- **Step `NothingStandingHolds`.** Fresh hub, so `Conditions` returns `""`. Correct.
- **Step `HandOverMarkOfTheRunStops`.** It writes the mark, and `Conditions` returns `reasonHandedOver` (`run.go:186-190`). The reset then calls `DropHandOverMark`. If that drop did nothing, step 3 would get `reasonHandedOver` where it wants `""`, so a failed drop is noticed. Correct.
- **Steps 3–6, the NotFastForward, Rewound and Gone refusals, the last one with the beam.** `PairRefusalStands` removes these classes through `RescuesPast` (`fabriccore/failedpush.go:188-194`), so each returns `""`. Two cases also return `""` and go unnoticed: a block that recorded nothing, and a clear that did nothing. Both were true of the old per-subtest form too, so the diff introduces neither. `Conditions` never reads the board (`run.go:177-192`); `beamPair` only decides `deps.Parent`. Correct as an equivalence.
- **Step `AnAuthRefusalStopsAPair`.** The Auth record stands (`fabriccore/failedpush.go:212-219`), so `Conditions` returns `reasonRefused`. The reset then clears it, but the only later step wants `reasonRefused` too, so nothing checks that this clear took effect. See the finding.
- **Step `RefusedPushOfTheRecordsBranchStops`.** The hook declines the push, the block fatals unless `PushPairAnchored` errors, and the refusal is recorded on the records branch, so `Conditions` returns `reasonRefused`. The reset after it does no harm, and nothing runs after it. Correct, under the condition the finding names.
- **Failure paths.**
  - A step that fails through `t.Errorf` still runs its resets; `t.Run` returns false and the flow returns. This matches "A failed step ends the flow".
  - A block that calls `t.Fatalf` skips the resets; `passed` is false and the flow returns. Correct.
  - A failing `ClearPushFailure` or `DropHandOverMark` fatals with its error, and the flow ends. Correct.
- **Board reset (`pairBoardEntry`, line 106).** After step 1 the board holds a non-beam `task1` entry that the fresh hub did not have. The only reader is `beamPair`, which returns false both with no entry and with a non-beam entry (`parentseams.go:48-63`). `Conditions` does not read the board. No effect on any step. Correct.
- **Loop variable capture.** `t.Run` without `t.Parallel` runs synchronously, so the closure's `step` is the current step. Correct.

**Findings**

1. **LOW, class `design`.**
   - Location: `internal/runpusher/newdeps_conditions_integration_test.go:98`, the reset after `AnAuthRefusalStopsAPair`.
   - Summary: on the shared hub, `RefusedPushOfTheRecordsBranchStops` passes even when the records-branch refusal does not stand, as long as the code-branch Auth record from the step before survived its reset. No step expects `""` after the Auth step, so a clear that did nothing would go unnoticed. Before the diff, that step ran on a fresh hub, so only its own records-branch record could produce `reasonRefused`.
   - Evidence:
     - `RefusedPushStands` in `internal/fabriccore/failedpush.go:212-219` matches a standing record of either the records branch or the code branch.
     - The step order is at `newdeps_conditions_integration_test.go:83-99`.
   - Fix: let the reset after the Auth step, or every step's reset, assert that `Conditions()` returns `""`. Another way is to run the Auth step before one of the steps that want `""`.

Tool calls:
1. Greps of `PushPairAnchored`, the Auth classification and `RescuesPast`: my context lacked which classes `PairRefusalStands` drops.
2. Read `fabriccore/pushside.go:465-500` and `RefusedPushStands`: my context lacked how a declined records push is classed and the rule that matches records to branches.

I created no throwaway repositories.
