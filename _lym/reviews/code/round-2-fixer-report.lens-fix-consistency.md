```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set (commit `1a84ab0cf` plus the `_lym/landing/summary.md` edit).

1. MEDIUM. Changed text: `holdSevere` in `internal/dobbyengine/severe.go`, which now always returns a non-zero `HeldAt`. It disagrees with the `severeHalts` doc comment, "A run whose level is not on keeps no memory, so nothing it did under autonomy is chased or reminded of."
   - The `run.State == runStatePaused` case calls `holdSevere(recorded, now)` before any check of the level.
   - Before the fix, an empty memory stayed empty. Now `sameSevere` sees a changed `HeldAt`, and `saveSevere` writes `severe.held_at` into the state entry of every paused run, including one whose level is off or unread. It creates the entry if there is none.
   - The memory is cleared only at the first driven tick whose level reads (`next = SevereState{}`).
   - No wrong chase follows. The comment's first clause is false while such a run is paused, and `doc.go`'s "It ends ... with an autonomy level that reads off" is false in the same case.
   - Either gate the pause record on a level that is on, or on non-empty memory where the level is off, or reword both comments.

2. LOW. Changed text: the new `SevereState.HeldAt` and `LiftedAt` fields. Two descriptions of that memory still name only posts and chases:
   - the `SevereState` type comment, "the dobby's memory of what it posted and chased about one run";
   - `internal/dobbyengine/state.go:108`, "Severe is what the dobby posted to Slack and chased about the run under autonomy."

   The struct now also records when a pause covered and left the run. `doc.go`'s State.Runs bullet was updated and these twins were not.

Checked and in agreement:
- The Chases section of `role-autonomy.md` ("one not yet chased is chased `beam.halt_chase_min` minutes after the lift") now holds for a stall opened under a pause.
- `orch-role.md` only points at that section.
- The grep of `docs/research/orch-unattended-rules.md` showed no pause timing claim.
- The edited sentence in `_lym/landing/summary.md` agrees with `doc.go`.

Tool calls (1):
- One grep over `docs/research/orch-unattended-rules.md`, `contracts/orchrole/orch-role.md`, `internal/dobbyengine/state.go` and the files naming `halt_chase_min` or `SevereState`. My context had not shown the sibling text in these files.
