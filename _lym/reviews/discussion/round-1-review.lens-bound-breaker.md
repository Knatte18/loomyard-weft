```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: attack every bound, guard, ordering promise and claim about existing code in the decision record, and report each one I broke with a counterexample.

**Claims attacked**
- D1: trust means only the token's login wrote the issue and its comments. Held for the listing; pull requests are filtered out (`internal/hubissues/hubissues.go:97`).
- D1: this hub's origin is selfreport's target. Held: `internal/selfreportengine/selfreport.go:28` matches `git remote -v`.
- D1: trust is judged from a fresh read at write time. **Broken**: the text and the trust come from separate reads (finding 1).
- D2: one intake agent, and the verb refuses while one is live. Held.
- D3: a value below 5 is refused at load, like `halt_chase_min`. Held: `internal/dobbyengine/config.go:175,220`.
- D3: a re-exec inside the interval lists nothing. Held.
- D5: a strand that outlives its record writes nothing. Held.
- D5: "no unmarked text lands", for a strand started over a mixed listing. **Broken** (finding 2).
- D5: the strand's allowed net changes are bounded. **Broken**: a label-only upsert can add `bug` (finding 3).
- D5: a failed trust read refuses the write. Held.
- D6: the held set keeps a backlog from turning into tasks when `full` is switched on. **Broken** on a second switch-on (finding 4).
- D6: "a dobby with no seen set" holds every note. Ambiguous for an empty seen set (finding 9).
- D6: at most one line per interval plus one per due note. Held.
- D7: the board's task guard admits the orch. Held: `internal/boardengine/taskguard.go:35` refuses only run-agent sessions.
- D7: tasks come only from notes a `[dobby triage]` line lists, and never from held notes. **Broken**: the line's sender is never checked (finding 5).
- D8: `commitDirty` stages the whole tree under the board's write lock. Held: `internal/boardengine/sync.go:70-86`.
- D8: a failed append, such as a lock timeout, never fails its verb. **Broken**: the lock never times out, and D5 makes GitHub calls under it (finding 6).
- D8: lines are time-ordered within one machine. Held, apart from clock steps.
- D9: every committed board write makes an event. **Broken** on a rolled-back write (finding 8).
- D9: replay reports a lost or refused write as an event. **Broken**: no site can write it (finding 7).
- Constraint: a commit replays by entry only when every path in it is claimed. Held: `internal/fabricengine/replay.go:681`.
- Constraint: the replayer is registered wherever the board's is. Held, if `boardkit.InstallReplay` counts (`internal/testkit/boardkit/boardkit.go:31`).

**Findings**

1. **BLOCKING · design · D1/D5 `outsider_text` mark.** An outsider comment deleted between the agent's read and its write lands unmarked.
   - Counterexample: an outsider comments on trusted issue N after the dobby's listing. The agent's `lym board intake list --full` fetches comments fresh and shows it. Following `role-intake.md`'s comment-split rule, the agent upserts a note quoting the comment. The outsider then deletes the comment.
   - At write time the fresh trust read sees only the token's login, so the note is unmarked, enters D6 triage, and D7 releases a darn task carrying outsider text.
   - The same window exists inside one `intake import`: the content is fetched by the CLI (`InboxIssue`, whose comments carry no author: `internal/boardengine/intake.go:32`) separately from the write-time trust read.
   - The rationale claims "a mark written with the text outlives a comment its author later deletes", but that only holds once the mark is written.
   - Evidence: `decision-record.md:116-123,131`; `contracts/orchrole/role-intake.md` (comment split); `internal/hubissues/hubissues.go:123-147`.
   - Fix: judge trust from the same read that produced the text, for example per-comment authors carried in `--full` output. Or record in the intake record, per issue, any outsider author seen during the strand's life, and mark every note naming that issue.

2. **BLOCKING · design · D5 mark rule against D2's verb start.** A strand started over a mixed listing writes outsider text under a trusted issue number.
   - Counterexample: `lym board intake start` lists every open issue, so the agent's context holds untrusted issue Y. Steered by Y, it upserts a new note whose `issues` names trusted issue X from the same listing.
   - The mark is judged only on the issues the note names (`decision-record.md:119`), so the note is unmarked and becomes eligible for triage.
   - Evidence: `decision-record.md:62,107,119`.
   - Fix: mark every note written by a strand whose listing holds any untrusted issue, judged per strand rather than per named issue.

3. **MEDIUM · design · D5 allowlist ("an upsert that only adds labels to an existing note").** An intake strand can add `bug` to any note and push it into automatic triage.
   - Counterexample: an outsider issue steers the agent to add `bug` to an operator's enhancement or research note. The note becomes a bug note under D6 (`decision-record.md:136`), and D7 promotes and releases it overnight.
   - The D5 bound does not name this.
   - Evidence: `decision-record.md:108,136`.
   - Fix: refuse adding `bug` (or any type label) to an existing note from the strand, or mark the entry `outsider_text` when the strand relabels it.

4. **MEDIUM · design · D6 held set.** The rationale's guarantee holds only on the first run.
   - Counterexample: `full` runs on day 1, so a seen set exists. The operator then runs at `true` for a week while runs file 10 bug notes. Back at `full`, none are held: all are unseen and listed `new`, and all are past `beam.triage_wait_h` since creation, so they come `due` at once. The orch turns the backlog into released tasks.
   - Evidence: `decision-record.md:140,146,154`.
   - Fix: hold every unseen bug note found on the first tick after the prime's level changes to `full`, not only when no seen set exists.

5. **MEDIUM · design · D7 bound.** The orch never checks who sent a `[dobby triage]` line, so the held set and the autonomy filter rest on the line's text alone.
   - Counterexample: any strand (a run agent, or the intake agent steered by an issue) posts a line opening `[dobby triage] autonomy: full` that lists held notes, or notes whose autonomy is below `full`.
   - The orch's re-check is `lym board get`: still a bug note and not marked. It cannot see the held set, so it bundles and releases the operator's held notes.
   - Evidence: `decision-record.md:141,160,172`.
   - Fix: the role text settles only a line whose creel sender is `&lt;shortname&gt;:DOBBY`. Or the re-check reads a verdict the dobby records.

6. **MEDIUM · design · D8 "a lock timeout … never fails the verb" and D5's trust read in the write section.** Appends can hang instead of failing.
   - `lock.AcquireWriteLock` blocks with no timeout (`internal/lock/lock.go:31-40`), so a lock timeout never happens: a blocked append hangs its verb.
   - D5 puts GitHub calls (`GET /user`, the issue, every comment page) inside the board's write section (`internal/boardengine/board.go:112-120` holds the lock throughout). Every board write, and every verb that appends an event (config set, loom verbs, the dobby tick), then waits on GitHub latency, which no limit bounds.
   - Evidence: `decision-record.md:105,116,187-192`.
   - Fix: read trust before taking the lock and pass the verdict in (this also helps finding 1). Have the append use `AcquireWriteLockWithin` with a stated wait, and state that bound.

7. **MEDIUM · design · D9 "a local board change the board's replay reports lost or refused writes an event".** The record names no site that can write this event.
   - Replay runs in fabricengine inside the spawned pusher process. Losses are only logged there (`internal/fabricengine/bolt.go:505-518`), and PATTERN-fabric-boundary forbids fabric importing `hubevents`.
   - The board replayer's `Apply` runs over the replay's checkout under its caller's locks (`internal/fabricengine/boltreplay.go:22-26`), so an append from there writes the Bolt tree in the middle of a replay.
   - Evidence: `decision-record.md:209`.
   - Fix: name the site and lock that write it, for example the board-sync caller after replay returns its outcome, appending under a fresh board lock. Or drop the claim.

8. **LOW · design · D9 board-write event.** A board write that rolls back leaves an event for a change that never happened.
   - The write section saves, then `afterSave` and the render can fail and roll the store back (`internal/boardengine/board.go:194-218`). An append placed before that point records the rolled-back change.
   - Fix: append only after the render succeeds.

9. **LOW · consistency · D6 "a dobby with no seen set".** "No seen set" and an empty one are not told apart.
   - Counterexample: a first run under `full` finds no bug notes and stores an empty seen set. If an empty set is read back as absent (for example through `omitempty`), every later bug note is put into the held set and triage never fires.
   - Evidence: `decision-record.md:140`.
   - Fix: key the hold on a recorded "triage initialized" stamp rather than on the set's presence.

No throwaway repositories were created.

**Tool calls**
1. `internal/boardengine/board.go:100-135`, `intake.go` symbols and `spawn.go`: needed the write section's lock span, the import's content source and the pusher spawn, which the manifest lacked.
2. `internal/hubissues/hubissues.go:83-150`: needed whether the listing filters pull requests and whether comment reads are fresh, which the manifest lacked.
