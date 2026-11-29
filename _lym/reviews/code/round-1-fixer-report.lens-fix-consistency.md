```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set for agreement with its surroundings (fix-consistency lens).

1. **MEDIUM**: `contracts/orchrole/orch-role.md` item 2, the new "A second exception is a run that stopped while a `lym tender pause` entry covered it: dobby resumes it once no entry covers it, unless a hold …".
   - The code also leaves a run stopped while a pause intent holds it. `liftResumable` returns `!run.Verdict.PausedByIntent`, pinned by the `ARunAPauseIntentStillHolds` row, and `_lym/landing/summary.md` lists "a run a pause intent still holds".
   - `lym tender pause <slug>` records that intent (`request.Record = intents.Record` in `pauseCmd`), and the resume help says only a resume with a slug clears it.
   - So an orch reading this text can wait on dobby for a run that dobby will not resume. This was not driven end to end: whether a no-slug resume leaves a shed-paused run's intent set is read from the resume help and `Resume`'s `req.Clear` path.

2. **LOW**: `internal/adoptcli/holdcheck.go`. Only the doc comment at line 404 was updated for hold-reason entries, and its twins still say every bolt-hold entry is lifted:
   - line 52: "DropBoltHold lifts this machine's bolt-hold entries"
   - line 119: "lifts the bolt-hold entries"
   - line 415: "lifts the bolt-hold entries the record … holds now"
   - line 224, an emitted line: "the worktree's dobby lifts them at its next tick"

3. **LOW**: `internal/tenderengine/bolthold.go`, `BoltHoldRequest.HoldsParentLock` (line 38). It still says "A slug that does gets no entry and has its bolt-hold entry lifted", while the `Standing` field comment just above now carries the hold-reason exception. An entry with a hold reason is turned into a live hold instead, so "lifted … so the gate does not hold its step in flight" is not true for it.

4. **LOW**: `internal/dobbyengine/doc.go`, the new lines "A run held by an entry carrying a hold reason, the orch's hold, is never resumed this way, / even by a hold set and lifted between two ticks, which the pause record's resumed entry shows." "Resumed … even by a hold" reads as the hold doing the resuming. The intended meaning is "this holds even for a hold set and lifted between two ticks".

Tool calls:
- One grep over `internal`, `contracts` and `docs/overview.md` for "bolt-hold entry/entries … lift/drop" and "dobby does not resume" wording. My context lacked the full set of twin texts, including the other `holdcheck.go` lines.
