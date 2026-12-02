```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: does every refusal, step and test the fix introduced lead somewhere that makes progress?

**[MEDIUM] Decision record, D5: the way forward for a refused fold leaves the issue open, so the same issue comes back every interval.**
- Changed text: "A creation, promotion, fold or type-label refusal names a new note (`"kind":"note"`) naming the issue as the way forward". D2's matching addition reads "A fold the board refuses, because the entry is run-held or is a task, becomes a new note."
- `"kind":"note"` names an upsert, and an upsert does not close the GitHub issue. Only the import closes it: `internal/boardcli/intake.go`, `intakeImport` ("records the issue … then comments on it and closes it as completed", calling `repo.CommentAndClose`).
- The issue therefore stays open. Under D3 the dobby lists open trusted issues every `beam.intake_interval_min`, so it starts an agent over the same issue again. That agent upserts another duplicate note, or meets the same refused fold.
- `role-intake.md`'s run-held rule ("becomes a new note") works because the fork re-imports the issue as a new note.
- The fold refusal's way forward should be `lym board intake import` of the issue as a new note. A creation or promotion refusal can keep `"kind":"note"`.

**[MEDIUM] Decision record, D9: the event for a replay loss is written only when a board caller ran the pull, so most pulls write none.**
- Changed text: "fabric returns the replay's lost and refused changes to the board caller that ran the pull, and that caller appends one event per change after the pull returns and its lock is released".
- Most Bolt pulls are run by callers outside the board package, and one runs inside fabric itself:
  - `internal/fabricengine/hubpull.go:128` (fabric's own `NewBolt(boardDir).Pull`)
  - `internal/beamcli/dobbydeps.go:1056`
  - `internal/machinecli/cli.go:137`
  - `internal/adoptcli/caller.go:50`
  - `internal/battencli/catchup.go:176`
  - `internal/hubreconcile/walk.go:306`
  - `internal/fabriccli/fabric.go:702`
- A loss in a replay run by any of these reaches no named writer, so the bullet's event is never written for it.
- The fix should name every pull caller as an appender, or a single site that every Bolt pull's outcome passes through above fabric. Failing that, it should narrow the bullet to the board's own pulls and say that other pulls only log.

Checked and clean:
- D7: the `&lt;shortname&gt;:DOBBY` sender stamp exists (`internal/orchcli/notify.go:25` `DobbyProgram = "DOBBY"`).
- D8: the `AcquireWriteLockWithin` timeout path returns (nil, false, nil), which matches "failed append … logged".
- D5: the strand-end refusal and the "four outcomes" way forward can both be carried out.
- D6: the transition hold is reachable.
- The D2/D9 tier1 step carries the same live-strand setup the dropped criterion needed.

I created no throwaway repositories.

Tool calls:
- Grepped `internal` for the DOBBY sender constant and for every Bolt pull caller. My context held neither the dobby's creel stamp nor any pull caller outside `boardengine`.
- Grepped `internal/boardengine/intake.go` and `internal/boardcli` for whether import closes the issue. My context did not hold the import verb.
- Read the close lines of `intakeImport` in `internal/boardcli/intake.go` to confirm that import comments on the issue and closes it.
