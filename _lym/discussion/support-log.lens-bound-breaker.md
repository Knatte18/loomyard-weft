```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guard, ordering promise and claim about existing code in the decision record and support log.

**Findings**

1. **BLOCKING — D5, release clause.** The guard can release a task the orch made and left draft on purpose.
   - The rule allows a release of "a task it promoted from its listing". The guard judges the net change from the loaded board, and that cannot show who promoted a listed slug.
   - Counterexample: the orch's Releasing notes pass takes listed note X, which is past `beam.triage_wait_h` and listed due. The orch promotes X to a darn task and leaves it draft because it waits on a credential.
   - The agent then runs `lym board set-status '{"slug":"X","status":null}'`. X is listed, now a task, and in no project, so the guard passes and the draft is released against the orch's call.
   - Fix: allow the release only in the same write as the promote, through `merge` with `set_status`. Or have the guard record each slug the strand itself promoted and allow release only for those.

2. **MEDIUM — D5, merge clause.** Net-change judging cannot tell a merge from a plain remove.
   - The commit path hands the guards only `loaded`, `store`, `importedIssue` and `renamedFrom` (`board.go:185`, `:215`). No merge target reaches them.
   - "Remove a listed note into another note of its listing" and "a remove that is not a merge into a listed note" are therefore not decidable as written.
   - Counterexample: an `upsert-batch` that edits listed note A's body and drops listed note B nets out the same as a merge. A bare `lym board remove B` changes no other listed note, but nothing in the record says what rejects it.
   - Fix: name the signal, either a merge-target parameter passed from `MergeTasks` to the guard, or "a write that removes a note must be `MergeTasks` with a listed kept slug".

3. **MEDIUM — D1.** A suppressed line clears the dobby's owed flag.
   - `postTriage` clears `LineOwed` whenever `!freshFailed`.
   - D1 makes a line at `full` "not go" while an agent is in flight. That is neither a post nor a failure, so an owed line from an intake conclusion is dropped on that tick.
   - Fix: the record should say a suppressed line keeps `LineOwed`, or counts as failed for that flag.

4. **LOW — D6.** On a deadline or an unreadable report, the orch's hand-on line does not show what the agent already did.
   - The line is re-rendered over listed notes that are still notes, so notes the agent folded away just vanish from it.
   - Tasks it released are named only in a report that does not exist on these paths. The board-write events in the digest are the only trace.
   - Fix: have the dobby name the tasks the strand made and the notes it removed in the hand-on line, read from the board-write events or by comparing the board against the listing.

5. **LOW — D5, `triage_skip` clause.** "Set a non-empty `triage_skip` on a note of its listing" lets the agent overwrite a reason the operator set after the line was listed.
   - Fix: allow it only when the loaded note's `triage_skip` is empty.

6. **LOW — D5, promote clause.** A note parked after it was listed can still be promoted.
   - `covered()` drops parked notes only when the line is built.
   - The record names `checkParkedReleases` for releases only, so a promote to a draft task passes.
   - Fix: add "a promote of a parked entry" to the refusals.

**Claims attacked**

- D1 "one agent per dobby keeps two agents from bundling the same notes": held. Notes are filtered by `ParentBeam == dobby slug`, so dobbies do not overlap.
- D1 "a failed start posts the line as today": held. Notes enter `Seen` only after a post, so the orch is not posted to again on every tick.
- D1 "a line at `full` does not go while one is in flight": broken for `LineOwed` (finding 3).
- D1 "a restarted dobby concludes it": held, on the piecer's state model and `PATTERN-tolerant-records`.
- D2 "keys left out of run settings": held. No code matches `triage_` keys by prefix.
- D3 "`darn-from-triage` stays `orch` so a hand-on line's ask holds": held. `triageLine` reads its ask from that row.
- D3 unread level `off`: held.
- D5 "a promote of an `outsider_text` entry is refused" covers merges: held. `merge.go` carries the outsider mark from a removed note to the kept one.
- D5 "a note the orch took first is gone or a task, so the agent's write is refused": held for merge, promote and skip. Broken for release (finding 1).
- D5 merge versus remove: broken (finding 2).
- D5 "`checkTaskCreation` lets only the named strand through": held. The shell guard refuses a command that sets the strand variable, so a run agent cannot take the name.
- D5 `triage_skip` scope: weak (finding 5). Parked note: weak (finding 6).
- D6 "no line at `full` is dropped": held for notes. The orch's view is incomplete on deadline (finding 4).
- D6 "board writes are recorded with the strand as actor": held, per the intake precedent the exploration found.
- Open risk "an orch write after the agent's sees a task, not a note": held. The orch's pass takes only notes.

**Tool calls**

- Grepped `internal/boardengine` for `outsider` in merge: needed to know whether a merge carries the outsider mark; the context lacked `merge.go`.
- Grepped `internal` for `triage_` key handling: needed to rule out prefix matching on the new keys; the context lacked it.
- Grepped `board.go` for the guards' call sites and the remove and merge entry points: needed to know what the commit path hands a guard; the context had the guard bodies but not their call sites.
