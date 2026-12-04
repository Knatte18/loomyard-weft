```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- **G1:** a board entry, project or task, carries a `parked` field holding the operator's reason.
- **G2:** only the operator sets or clears it.
- **G3:** `set-status` refuses to release a parked entry or a member of a parked project, and names the reason.
- **G4:** dobby starts no run for such an entry.
- **G5:** full auto's release of buildable notes skips such entries.
- **G6:** `lym board list --text` shows the park on the row.

**Per change:**
- **C1, field and payload → G1.** `Task.Parked` and its trim in `normalizeTask` (`task.go`), `parkedKey` in `UpsertPayloadKeys` (`store.go`), the upsert `Use` and help text (`boardcli/cli.go`), `boardcli/doc.go` and the `# Park` section of `boardengine/doc.go`.
- **C2, operator-only guard → G2.** `checkParkChanges`, `parkChangeRefusal` and the call in `board.go`. Refusing an agent's removal of a parked entry that is not done also traces here, since that removal clears the park.
- **C3, release refusal → G3.** `Parks`/`NewParks`/`Of`, `checkParkedReleases`, `liftParkCommand` and the call in `board.go`. The `releases` helper pulled out of `stampReleases` in `queue.go` is forced by C3.
- **C3a, front-task carve-out in `Parks.Of` → no decision.** `park.go`, diff lines 363–365: `if current.Front { return "", "" }`.
- **C4, dobby hold → G4.** `TaskView.Parked` and `heldByEntry` (`dobbyengine/starts.go`), the `DobbyTasks` wiring (`battencli/dobbyreads.go`) and the dobby doc line.
- **C5, triage skip → G5.** `NoteView.Parked` and `bugNote()` (`triage.go`), the `bugNotes` wiring (`beamcli/dobbyintake.go`) and the dobby doc line.
- **C6, listing → G6.** `BriefTask.Parked`/`ParkedBy` filled in `ListTasksBrief`, and `RenderCompact` (`boardcli/text.go`). The JSON fields are forced, because `RenderCompact` reads `BriefTask`.
- **C7, replay field and `scopeChanged` doc → forced by C1.** The field has to survive sync, and a run-held entry has to accept it.
- **C8, `MergeTasks` keeps the park when it upserts a removed slug again → forced by C2.** Without it, an orch merge into a parked entry would read as lifting the park.
- **C9, `merge.go` move and ratchet down to 1364 → forced by C1/C6.** `store.go` grew while sitting at its length cap (`PATTERN-file-length`).
- **C10, `created`/`revised` help lines merged → forced by C1.** The upsert Long text had hit its cap (commit 8cc035012).
- **C11, tests → forced by C2–C6.** These are `park_test.go`, the `TestReadyToStart` row and the `TestIntakeStep_UnderFull` note.

**Per decision:**
- G1 is built by C1, with C7 and C8.
- G2 is built by C2.
- G3 is built by C3, and C3a narrows it.
- G4 is built by C4, and C3a narrows it.
- G5 is built by C5.
- G6 is built by C6.

**Findings**

1. **MEDIUM, scope.** `internal/boardengine/park.go`, `Parks.Of`. A front task that belongs to a parked project stands under no park. That task can therefore be released (`set-status`, any session) and started by dobby. The goal says `set-status` refuses to release "a member of a parked project" and that dobby starts no run for one; it makes no exception for front tasks, and the record carries no added entry licensing one.
   - Evidence: diff piece `005-internal-boardengine.diff` lines 363–365 (`if current.Front { return "", "" }`). The `park_test.go` row "the operator releases a parked project's front task" expects the write to pass (diff line 562).
   - The change description lists the exemption as a design choice ("A front task stands under its own park alone, so the upkeep tasks filed for a beam's worktree keep running"). That is the writer's own claim, not a recorded parent correction.
   - Fix: drop the `Front` early return in `Of` so front members of a parked project are held too, and flip that test row to expect a refusal. If the exemption is wanted, defer it to the parent for a ruling.

No other change lacks a decision, and every goal point has a change that builds it.

Tool calls: none. Every read the lens needed was already in the inherited context. I created no throwaway repositories.
