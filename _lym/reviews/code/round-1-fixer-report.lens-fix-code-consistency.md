```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings.

Sets left unchecked: F14 (I did not read the full docs of the recurring-note filing outside `recur.go`; a pattern search over `internal/boardengine/doc.go`, `docs/overview.md` and `contracts/specs` showed no stale sentence). F6, F7, F11, F12, F13, F15, F18 and F19 have no wider set I searched.

Findings:

1. **MEDIUM** (F4, F3, F5, F10), `internal/boardengine/doc.go:427-435`, unchanged though the behaviour it states changed.
   - Line 428 says FileEvaluation files when "a run started since the last evaluation did, and no task and no note marked as needed is open under the project". The count now runs from the filing, a closed operator step also makes one due, parked entries and operator steps do not hold it, and a parked project is due none.
   - Line 434 says "moved no check to passed". `progressed` now counts only failed to passed.

2. **MEDIUM** (F1), texts that still leave out the reached goal as an end of auto:
   - `contracts/orchrole/role-beams.md:37`: "The beam's dobby turns auto off when a limit is reached." Line 36 just above was updated.
   - `docs/overview.md:2959`: "its dobby turns auto off when a limit is reached or the approval is withdrawn."
   - `internal/beamcli/doc.go:80`: "turns auto off once when a limit of the budget is reached or the approval is withdrawn."

3. **LOW** (F1), `internal/beamcli/doc.go:76`: "It refuses a project with no approval, or with a budget that has reached a limit." `judgeGoal` now also refuses a reached goal, and the command help says so.

Tool calls:
- grep for auto-off and limit wording across `internal`, `contracts` and `docs`: my context held only the sites the fixer edited.
- grep for evaluation-due and drain wording: same reason.
- grep for `entry-types` readers and `goal_need` mentions: my context did not show the other agent texts.
- read of `internal/boardengine/doc.go:420-450` and `internal/beamcli/doc.go:73-100`, with a grep of the loom packages: neither doc was in my context.
