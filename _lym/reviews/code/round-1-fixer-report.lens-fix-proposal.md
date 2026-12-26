```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as proposed. I made no tool calls and created no throwaway repositories.

**1. MEDIUM: F4, the `SetOff` closure in `internal/beamcli/startgoal.go`**
An orch's first `start-goal` on a self-driven beam that is already up is refused, although nobody turned auto off.
- The proposal assumed such a beam has an empty `GoalWork`, which is false when its dobby is live.
- `recordGoalWork` writes `going` on the first tick after the approval (`work != current.GoalWork`), without turning anything on or off.
- Case: a self-driven beam is up, its level is inherited off (the hub default), the operator approves the goal, and the dobby ticks.
- The orch then runs `start-goal`, as `role-beams.md` tells it to. `SetOff` finds an inherited off and `GoalWork == "going"`, and refuses with "auto is off … only the operator does".
- The same happens on the rerun after a failed `TurnAutoOn`, although that error says to run the verb again.
- `ARerunOverABeamThatIsUpFinishesTheLastSteps` passes only because no dobby has ticked in it.
- A sound signal would be a record that auto came on under the goal, not `GoalWork`. That would miss a level the operator set on by hand, so it is a trade-off to decide or to state in the report.

**2. LOW: F5, `turnOnMissedAuto` in `internal/loomcli/pawlwiring.go`**
A failure here is never retried.
- `MarkBeam` has already marked the pair, so the resumed Beam-Up gets `marked == false` and skips the write.
- It also covers a failing `RecordGoalWorkGoing` on this path.
- The dobby and orch then come up without auto, although the racing `start-goal` reported that the run turns it on.
- A later `start-goal` run repairs it.

**3. LOW: F7, `readPullRequestSetting` in `internal/hubgeom/beammodes.go`**
It returns `SetBy: head.Name` for a value that the board entry's `end_pull_request` set.
The doc on `SettingValue.SetBy` in `internal/boardengine/beammodes.go` says "SetBy is the slug of the worktree whose own files set Value", which is now untrue for this cell, and it was not updated.

**4. LOW: F2, the rewritten rows in `internal/beamcli/startgoal_test.go`**
The "beam that is up" rows now have no batten status file, so they expect `account, start` on a beam that is already up.
A brought-up beam has a run record, so production does not produce that state.
The rows also no longer show that `start-goal` leaves a live run alone; only `TestCreate` covers that.
