```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

**Findings**

1. **LOW — `placed` / doc.go line added by the fix: a farm that goes down while the run already waits locally is not reported as such.**
   - The fix sets the "the farm is no longer up" cause only when the kept weighing picked the farm (`farmchoice.go`, `placed`: `choice.Machine == gateslot.MachineFarm.String()`).
   - Input: the run waits on this machine, with a weighing that picked local. The farm goes down, so `weighMachines` returns no farm and `last` stays the old local weighing.
   - The local grant then arrives with `cause == ""`, and `placeRun` prints `localPickLine`. That line quotes farm figures and says the machine choice kept the run here.
   - The new doc.go sentence says "A run kept here because the farm went down while it waited prints that instead". That holds only for a run that had moved to this machine because the farm went down.
   - F5's fix asked for the cause "when the grant came with the farm down". `placeTier` still passes no `farmUp` to `placed`, which the review flagged as unverified.

2. **LOW — `weighMachines` unread-pool record (`farmchoice.go`): the record leaves `Priority` at 0.**
   - `ChoiceRecord.Priority` has no `omitempty`, and 0 is `PriorityOther`, the iota zero value at `priority.go:33`.
   - A farm pick made because the pool was unread therefore records the run as rank "other" whatever `e.priority` is. The record is wrong, not just empty. `LocalUnread` is set, but `Priority` is not.
   - Setting `Priority: int(e.priority)` in that literal would fix it.

**Checked, no finding**
- `current.record = last`: `last` is non-nil whenever `weighed` is true, because `last == nil` is part of the update condition. The field is read only in the loop goroutine, so there is no race.
- A farm lost mid-wait moves to local with `current.record` being the old farm pick, which gives the "no longer up" cause on a local grant. This is correct.
- `runFarm` dereferences `e.placement.Choice`. Its only caller is `placeRun` (`farmroute.go:189`), which has just called `notePlacement`, so `e.placement` is non-nil. No test calls `runFarm` directly.
- `placed` with a farm-failure grant is unchanged.
- The rerun record: `rerunAfterFarm` ends in `report`, which writes with `e.placement` set to local. `placeRun` returns without a second `notePlacement` when `end.fallback == ""`, so the rerun record is not overwritten.
- `choiceNow` is used only in `weighMachines`. The `slotClock` call sites are unchanged, so the integration test's wait arithmetic holds.
- `localPickLine`: the `FarmHost == ""` branch is now unreachable, because the first weighing always carries the farm host. Removing it is sound.
- Tests that fail with the defect in place, as the parent ran them: the chooser literals, `Own`, `choiceNow`, the `placed` cause, the `Info` line and the rerun placement.
- `TestNotePlacement_LogsTheMachineAndCause` changes global logger state without `t.Parallel`. Its cleanup resets verbosity to 0, which ignores a `LYM_LOG_LEVEL` set in the environment. That is a negligible side effect.

Not checked, rubric says not a finding: no test fails if `current.record` is reverted to `last` (the F1 path), because no test drives a local grant that beats a move.

Throwaway repositories created: none.

Tool calls:
1. `grep` for the callers of `runFarm` and `placeRun`, and the `Priority` iota. My context did not show the callers or the zero value of the priority constants.
