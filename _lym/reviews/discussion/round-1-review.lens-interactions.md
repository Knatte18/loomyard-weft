```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked every pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches. Five pairs break.

**Pairs checked**
- D1 × D3 (the dobby lists trusted issues only; trust is read again at write time): held.
- D1 × D5 (fresh trust read; the mark is set when the text is written): held for an issue the write names. Broken through D2 × D5, below.
- D2 × D3 (one intake record shared by the verb and the dobby; "agent in flight starts nothing"; the verb refuses while the record names a live strand): held.
- D2 × D4 (the dobby concludes an agent the verb started, at every level): held.
- D2 × D5 (a verb-started agent's listing holds every issue; an upsert is marked only through the issues it names): broken (F1).
- D2 × D5 × D6 (unmarked notes from a mixed listing reach triage): broken (F1).
- D3 × D4 (failed set written by D4 and read by D3): held. An agent that ends with no `done` gives no failed set, so its issues are retried each interval, which is bounded.
- D3 × D6 (an interval's listing that started no agent triggers the triage line): held. A line can fire while an agent is in flight, and its notes are then seen once.
- D4 × D5 (record cleared after the stop; late writes from the strand are refused): held.
- D4 × D6 (a triage line after a conclusion; D4 runs at every level, D6 only under `full`): held.
- D5 × D7 (merge carries the mark; the orch skips marked notes it reads): broken by a race (F3).
- D5 × D8/D9 (trust read and event append in the same write section): held for ordering. The lock cost is outside my lens.
- D6 held/seen sets × an autonomy toggle (`full` → `true` → `full`): broken (F2).
- D6 "no seen set" × a first run with zero bug notes: ambiguous (F4).
- D6 × D7 (`new`/`due` marks drive bundling; a lone note waits for its due listing): held.
- D7 × D12 (`task` glossary line and board-policy exception): held. The `role-autonomy.md` severe-class line "you file none beyond a merge task" sits in the general list, and under `full` that class no longer applies.
- D7 × D9 (a why on every write): held.
- D8 × D9 (an event for a board loss the replay reports, under the board's write lock): broken (F5).
- D8 pruning × D8 replayer (origin's lines plus added lines, less pruned lines): held.
- D8 × Constraint 1 (replayer registered wherever the board's is, test binaries included): held as stated.
- D10 × D8 (a span past the retention bound): held.
- D10 × D9 (open approvals read from Slack post events): held.
- D11 × D3/D6 (keys shown on the README): held.
- Acceptance D1–D6 × D3/D4/D6: held.
- Acceptance D5 × D5 (fold into a task refused, fold into a note allowed): held.
- Acceptance D9 × D9/D10 (a config event "with entry"): broken (F6).
- Acceptance D8 × D8: held.
- Constraint 2 × D3/D6/D8 (where each key's default lands): held.

**Findings**

F1. Severity BLOCKING, class `design`, location `_lym/discussion/decision-record.md` D5 (with D2 and D6).
Outsider text can reach automatic triage unmarked through a verb-started intake.
- D2: `lym board intake start` lists every open issue, trusted and untrusted, and the agent reads them all.
- D5: an intake-strand upsert of a new note is marked only when "an issue its `issues` names is untrusted".
- So an agent steered by untrusted issue Y can upsert a bug note whose `issues` names trusted issue X from the same listing. The note lands unmarked, and under `full` D6 lists it and D7 makes it a released darn task.
- Evidence: decision-record.md lines 62, 107 and 119; `contracts/orchrole/role-intake.md` (the fork upserts comment-split notes that quote text and name an issue).
- Fix: when the strand's listing holds any untrusted issue, mark every note that strand writes.

F2. Severity MEDIUM, class `design`, location D6.
The held set protects a backlog only on the dobby's first run, not when `full` is switched back on.
- The seen set persists while autonomy is `true`.
- Bug notes filed under `true` are unseen when `full` returns, so they are listed `new`, and those past `beam.triage_wait_h` come due and become tasks.
- This contradicts D6's rationale: "the held set keeps a backlog from turning into tasks when `full` is switched on".
- Evidence: decision-record.md lines 139–141 and 153–154.
- Fix: also hold every unseen bug note when the prime's resolved autonomy changes to `full`, or keep the seen set up to date under every level.

F3. Severity LOW, class `design`, location D5 bound and D7.
"A marked note never enters automatic triage" holds only at the orch's read; nothing checks at promote or release.
- An import fold by an operator-started intake, or a merge, can mark a note between the orch's `lym board get` and its merge or promote.
- The orch then promotes and releases a marked entry.
- Evidence: decision-record.md lines 127 and 160–162.
- Fix: the orch reads the kept entry again after its merges and before it promotes, or the board refuses an orch promote of a marked note.

F4. Severity LOW, class `consistency`, location D6.
"A dobby with no seen set" does not separate an absent set from an empty one.
- A first run under `full` with zero bug notes leaves an empty set.
- If the next run reads empty as absent, every later bug note goes into the held set forever.
- Evidence: decision-record.md line 140.
- Fix: state that the seen set is recorded as present, even when empty, once the first run records it.

F5. Severity MEDIUM, class `design`, location D9 (replay-loss event) against D8 (append under the board's write lock).
D8 names only the board's write section as a caller that already holds the lock. The replay that reports a loss runs inside fabricengine's Bolt pull, which takes that lock itself.
- `internal/fabricengine/bolt.go:74-85`: `acquireWriteLock` takes `BoardWriteLockFile`.
- `internal/fabricengine/bolt.go:505-519`: `logReplay` only logs `Lost` and `Refused`.
- `PATTERN-fabric-boundary` forbids fabric writing the event.
- So the record never names which caller writes the loss event, or whether it holds the lock then. An append made inside the held lock through a second `AcquireWriteLock` deadlocks; `internal/lock/lock.go:31-40` blocks with no timeout.
- Fix: name the caller, the board's sync above fabric once the outcome returns and the lock is released, and state that fabric returns the outcome.

F6. Severity NIT, class `consistency`, location the D9 acceptance criterion.
It asks to read "one event each with actor, entry and why" for a config set, but D10 says config events have no entry.
- Evidence: decision-record.md lines 234 and 296.
- Fix: drop "entry" for the config-set event.

Out of my lens, noted only: D9 has `configengine.Set` write events, but `fabricengine` imports `configengine`, so `configengine` importing `hubevents` (which implements `fabricengine.BoltReplayer`) would be an import cycle. The handler covers this.

**Tool calls**
1. grep of `writePushed` in `boardengine` and lock use in `fabricengine/bolt.go`: to find whether the Bolt replay runs under the board write lock, which the manifest did not show.
2. Read of `internal/fabricengine/bolt.go:70-95` and the `PullThenCommitWritten` locking: to confirm that fabric takes `BoardWriteLockFile` itself.

I created no throwaway repositories.
