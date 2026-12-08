```yaml
lens: fix-proposal
outcome: reported
```

Checked the proposals carried out as written: F2, F3, F4, F5, F6, F7, F8, F9, F10, F12 and F13. I skipped F1 and F11, which were fixed in the fixer's own way.

**MEDIUM: F5's way forward cannot be carried out as written.**
- **Changed text:** `internal/driftengine/verifywindow.go`, the refusal in `ReopenJudgeWindow`: "drift: the records differ from their newest drift-records commit, so the judge's snapshot was not set aside; way forward: lym drift amend <slug> --restore, then run lym loom goto --to <row> again". The goto hook wraps it in `reopenJudgeWindowAfterGoto`.
- **Case:** a goto onto Drift-Recheck over hand-edited records. The goto has already written its move, and it leaves the run paused at the target. The operator then runs `lym drift amend <slug> --restore`, as the message says. `admitAmend` refuses it, because Drift-Recheck is paused and amend is admitted only at a blocked row: "drift amend refused: Drift-Recheck is paused, and amend is admitted only at its halt".
- **The sequence that works:** `lym loom resume`, whose pass halts first on `rec.Mismatch` with `recordsMismatchReason`. Then `lym drift amend <slug> --restore`. Then the goto again.
- **Evidence:**
  - `internal/shedengine/goto.go:155` and `:298` set `cur.State = StatePaused`; the `shedverbs/goto.go` header says goto "leaves it paused".
  - `internal/driftengine/amend.go` `admitAmend` refuses when `runState != shedengine.StateBlocked`.
  - `verify.go` `pass` halts on `rec.Mismatch` before it reaches the judge session.

The other proposals hold:
- **F2 and F7:** the snapshot is written only after the amendment commits, and an untracked path's copy is refreshed or removed in that same write.
- **F4:** leftOut is taken from the full list of changes.
- **F6:** the two steps' errors are joined.
- **F8:** the reconcile's commit holds only config-directory files, written as `anchorRel` joined with `ConfigFileRel(module)`, so `path.Dir` equal to `configengine.ConfigDir(AnchorRel)` matches every file it commits.
- **F9:** the only non-test wiring that sets `RecordsChangedSince` (`driftwiring.go`) also sets both new seams, and envkit was extended.
- **F12 and F13:** no case found.

No throwaway repositories created.

Tool calls:
1. Listed the goto files and grepped `shedverbs/goto.go` for state words, to learn the state a goto leaves; my context lacked the goto code.
2. Grepped `shedverbs/goto.go` for its state handling; nothing useful came back.
3. Read the `shedverbs/goto.go` header and grepped `shedengine/goto.go` for the paused state; this confirmed it.
