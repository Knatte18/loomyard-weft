```yaml
lens: fix-code-correctness
outcome: reported
```

Task: a correctness check of the code the fix changed.

1. **MEDIUM** — `internal/beamcli/startgoal.go`, the `SetOff` closure's `return record.GoalWork != ""` (F4): `going` does not show that auto ever came on, so an orch can be refused over a beam whose auto nobody turned off.
   - **Why:** `recordGoalWork` (`internal/dobbyengine/goalautonomy.go`) records `going` whenever the approved goal stands with no limit reached, whatever the autonomy level.
   - **Case:** `group` is self-driven and up with a live dobby, the hub default is auto off, and the operator approves the goal. The next start step records `going`. The orch's first `start-goal group` then reads the level as inherited off with `GoalWork != ""`, and is refused.
   - **Rerun:** the same happens after `TurnAutoOn` fails on such a beam. The error says to run the verb again, and the orch's rerun is refused.
   - **Contradiction:** the review's premise, "A beam that was up before the approval has an empty GoalWork", holds only for a beam with no dobby, such as a root-driven one. The new texts ("a beam that had auto turned off", "auto turned off, also one the operator set back to inherit") do not describe this refusal.

2. **MEDIUM** — `internal/hubgeom/beammodes.go`, `readPullRequestSetting` (F7): a sibling doc now says something the code no longer does.
   - `boardengine.BeamMode.PullRequest` is documented at `internal/boardengine/beammodes.go:52` as "beam.pull_request as it resolves for the members".
   - For a beam marked for an end pull request, the field now holds how the beam itself lands (`review`), while its tasks still resolve their own places.
   - The fix left that comment unchanged.

3. **LOW** — `internal/loomcli/pawlwiring.go`, the `MarkBeam` closure and `turnOnMissedAuto` (F5): the second read is not retried.
   - If `turnOnMissedAuto` fails after `fabricengine.MarkBeam` returned true (the board read, the config write, the commit or `RecordGoalWorkGoing`), Beam-Up fails.
   - On resume `MarkBeam` returns false and `writeNewBeamSettings` returns early, because `origin.Beam` is set. The bring-up step then starts the dobby and orch without auto.
   - The verb had already reported that the run turns auto on. A `start-goal` rerun repairs it; a resume of the run does not.

I made no tool calls and created no throwaway repository.
