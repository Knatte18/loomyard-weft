```yaml
lens: interactions
outcome: reported
```

I reviewed the decision record through the interactions lens: pairs of decisions over shared state, their failure and restart paths, and each acceptance criterion against the decisions it touches. One finding is BLOCKING.

**Pairs checked:**
- D6 seed × D6 due trigger × D6 line contents: broken (F1).
- D8 append lock × D9 events from the board write section: broken (F2).
- D4 record clear × D5 guard and mark: broken (F3).
- D5 fold-into-note mark × D7 acting on an earlier line: broken (F4).
- D2 agent's creel report × D4 `[dobby intake]` line: overlap (F5).
- D9 board-write-section event × D9 intake import event: overlap (F6).
- D6 triage line × D7 "only under full": unclear (F7).
- D2 × D3, shared record, a verb-started agent and the dobby's next interval: held.
- D3 failed set × D2 verb that takes every issue: held.
- D2 × D5, listing in the record, list and import limited to it, untrusted import marked: held.
- D5 merge carrying the mark × D7 merging only unmarked listed notes: held.
- D4 conclusion × D6 line after conclusion, notice retry and the seen set updated only on success: held.
- D8 prune × D8 replayer, union by id less the commit's pruned lines: held.
- D9 status events × D9 exclusion of row-by-row status writes: held. Release and draft go through SetStatus, row steps through SetRunStatus, and landings through the dobby.
- D7 profiles × D12 board-policy, solid for a bundle: held.
- D10 × D8 retention: held.
- D11 × D3, values as the prime resolves them: held.
- D1 × D3, trusted listing with comment reads: held.
- Acceptance D6 bullet × D6 text: broken (same as F1).
- Acceptance D9 bullet × D8 lock: depends on F2.
- The other acceptance bullets and constraints against their decisions: held.

**Findings:**

1. **BLOCKING — D6, seed against the due trigger.** As D6 is written, the seeded backlog becomes tasks, which the seed rule exists to prevent.
   - The seed rule lists none of the bug notes the board held when the seen set was seeded.
   - The due trigger fires for any bug note that has waited `beam.triage_wait_h` since creation and has not been listed due. Seeded notes are older than a day, so all of them come due on the first probe tick.
   - Each line also lists "every bug note then on the board", seeded notes included.
   - D7 then turns any group holding a due note into a released task.
   - The D6 acceptance bullet ("a seeded note … not listed") contradicts the decision text.
   - Fix: leave seeded notes out of the line's contents and out of the due trigger.

2. **MEDIUM — D8 × D9, the board's write lock is taken twice.** If the event is appended inside the board's write section, the verb blocks on its own lock.
   - D8's append takes "the board's write lock".
   - D9 writes the board event from inside the board's write section, which already holds that same lock: `board.go:112-116` and `commitDirty` both acquire `BoltLockPath(boardPath, writeLockFile)`.
   - `flock` is held per open file description, so a second acquire in the same process blocks.
   - The record should say that the board write section appends under the lock it already holds, or after releasing it.

3. **MEDIUM — D4 × D5, an intake strand outlives its record.** That strand's writes then go unguarded by the listing and unmarked.
   - D4 clears the intake record even when stopping the strand fails; the failure is only logged.
   - With no record, D5's "writes from the intake strand are marked when the listing holds an untrusted issue" no longer applies.
   - A live intake strand could then upsert a new note holding outsider text, unmarked, and it would enter D6 and D7 triage.
   - Fix: D5 refuses every write from an `intake` strand that no live record names.

4. **MEDIUM — D5 × D7, the orch acts on a stale line.** A listed note can be marked after its line went out.
   - D5 lets an operator-started intake fold an untrusted issue into an existing note, which marks it.
   - D7 acts on the notes an earlier `[dobby triage]` line listed, and "never takes a note the line does not list" does not cover a mark set after the line.
   - Fix: D7 re-checks `outsider_text` and the bug-note conditions on the board before it merges or promotes.

5. **LOW — D2 × D4, two reports for one intake.**
   - The agent posts its report path to its parent through creel (D2), and the dobby posts a `[dobby intake]` line for the same run (D4).
   - The orch may handle `failed` lines twice.
   - Fix: keep one channel, or say the orch acts only on `[dobby intake]`.

6. **LOW — D9, two events per intake import.**
   - An intake import is a committed board write, which the board-write-section bullet records.
   - The import is also listed as its own event source.
   - Fix: say which of the two writes the event.

7. **LOW — D6 × D7, the level the orch settles under.**
   - D6 lists notes by each note's resolved autonomy and is not gated on the prime's level.
   - D7 says a line "reaches it only under full", and `contracts/orchrole/role-autonomy.md` settles a notice under the `autonomy:` value the notice carries. The triage line carries none.
   - When the root is at `true` and a beam's notes are at `full`, it is unclear which level the orch settles the line under.
   - Fix: the line carries `autonomy: full`, or D6 requires the prime to be at `full`.

Tool call made: I grepped `internal/boardengine/board.go`, `sync.go` and `internal/configengine/set.go` for the lock calls, to see whether the board write section and `commitDirty` take the same lock; my context held only the subagent's summary. They do.
