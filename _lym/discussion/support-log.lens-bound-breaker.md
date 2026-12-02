```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I tried to break each bound, guarantee and claim about existing code in the decision record.

**Findings**

1. **BLOCKING** — D8 × D9, the event append's lock.
   - **Summary:** writing an event from inside the board's write section deadlocks the process that is writing.
   - **Evidence:** the board write section already holds this lock: `internal/boardengine/board.go:112-116` takes `flock.AcquireWriteLock(BoltLockPath(boardPath, writeLockFile))`. D8 has every append take "the board's write lock", the same `writeLockFile` that `commitDirty` takes. D9 writes the event "in the board's write section".
   - **Why it blocks:** `lock.AcquireWriteLock` (`internal/lock/lock.go:31-40`) calls `flock.New(path).Lock()` on a new file descriptor, and it blocks. Linux `flock` locks per open file description, so a second exclusive lock from the same process waits forever.
   - **Fix needed:** the record must say either that the event is appended through the lock already held (a handle passed in), or that it is appended after the section releases the lock.

2. **BLOCKING** — D6 seeding vs. the due trigger and the line's contents.
   - **Summary:** seeded notes come back as `due` on the next probe tick, and every line lists them anyway. So the backlog becomes tasks.
   - **Counterexample:** at first run the seen set is seeded with notes A and B, both labelled `bug` and `dobby`, created days ago. On the next probe tick each has waited more than `beam.triage_wait_h` "since its creation" and "no line has listed it as due", so both are listed `due`. Also, "The line lists every bug note then on the board", which takes in seeded notes. D7 then makes {A, B} one task and releases it.
   - **Conflict:** this breaks D6's claim that "notes from before then stay the operator's" and Auto-mode assumption 4.
   - **Fix needed:** seeded notes must be left out of both the due rule and the listing.

3. **BLOCKING** — D1 and D5, outsider text arriving between the listing and the agent's writes.
   - **Summary:** trust is fixed when the dobby lists the issues, but the agent reads comments live later.
   - **Counterexample:**
     1. At t0 the dobby lists issue #5, written by the operator with no comments. It is trusted, so the record says the listing holds no untrusted issue.
     2. At t1 an outsider comments on #5.
     3. The agent runs `lym board intake list --full`, which returns live comments, and imports #5. `import` reads comments live (`internal/boardcli/intake.go:212,326`).
     4. Following the stencil's split rule, the agent upserts a separate `bug` note quoting the outsider's comment.
   - **Why the mark misses it:** D5 marks the intake strand's writes only "when the record's listing holds an untrusted issue", which was false at t0. The split note is unmarked, D6 lists it, and D7 starts a task. This is the provenance hole the earlier task's Discussion circled on.
   - **Ambiguity:** D5 does not say whether import's own `outsider_text` check judges trust live, at import time, or from the listing.
   - **Fix needed:** judge trust live at every intake write, or refuse to split a comment whose author is not the token's login.

4. **MEDIUM** — D8, version skew in Bolt replay.
   - **Summary:** an older lym without the events replayer cannot replay a Bolt commit that carries the event file.
   - **Evidence:** a commit replays only when every one of its paths is claimed (`internal/fabricengine/replay.go:681-685`). `commitDirty` stages the whole tree, so a board pusher commit mixes `board.json` with the event file.
   - **Counterexample:** a running older build, such as an older dobby or pusher on another machine (the gap the `config-version-skew` entry covers), commits or replays that mixed commit. It finds the event path unclaimed and cannot replay the commit, so board changes stall.
   - **Gap:** the record's Constraint only says "before any line is written"; it does not bound skew between builds.

5. **MEDIUM** — D9, dobby events repeating on every probe tick.
   - **Summary:** nothing says each halt is recorded only once.
   - **Evidence:** D9 has the dobby write an event for "a halt it reads with its settle stamp". The dobby re-reads every run on each probe tick, and its record of what it has posted (`State.Runs`) covers chases and severe posts only.
   - **Counterexample:** a halt left open for 8 hours gets one event per probe tick, which floods the record that D9's rationale wants kept readable.

6. **LOW** — D9, double events.
   - **Summary:** `lym board intake import` writes the board through the write section, and that section's event and D9's separate import event both fire, giving two events for one import.

7. **LOW** — D8, the order the pruning check relies on.
   - **Summary:** D8 orders the file only on replay; local appends do not sort.
   - **Counterexample:** a writer stamps its line at time T and then waits for the lock while another writer appends at T+1. The file is now out of time order, so its first line can be younger than an older line further down, and the check of "the oldest line" misjudges when to prune.

8. **LOW** — D3 and D4, the prime's owner machine changing while an agent runs.
   - **Summary:** two intake agents can run at once.
   - **Evidence:** the intake record sits in the old owner's machine-local `.lym/beam/`.
   - **Counterexample:** after `lym adopt` moves the prime, the new owner's dobby sees no record and starts a second agent under `full`, and the old agent is never concluded. Only the CLI's settle-once rule limits the damage.

9. **LOW** — D1, collaborators editing issues.
   - **Summary:** an issue body edited by someone else still reads as written by the token's login.
   - **Evidence:** `user.login` names only the author; a collaborator with triage or write access can edit the operator's issue body after it was filed.

**Claims I attacked that held**

- D3: the re-exec guard inside the interval, the refusal of a value below 5 at load, and a single agent per dobby.
- D4: the notice is posted before the record is cleared, so a failed notice is retried.
- D5: the bound that the guard trusts the strand name is stated, and a `merge` carries the mark.
- D6: a note enters the seen set only once its post succeeds.
- D7: the role-text bound is stated as an open risk, and listed notes are never marked, so `merge` carries no mark into a promoted note.
- D8: pruning and replay by line id keep both machines' appends and the prune.
- D8: board replay (`internal/boardengine/replay.go`) does not pass through the write section, so a replayed change writes no duplicate event.
- D8: the claim that `commitDirty` commits the whole tree under the board's write lock (`internal/boardengine/sync.go:68-76`).
- D10: what waits for the operator comes from recorded Slack posts.
- D2: a dead verb-started strand does not block a new start.
- D1: an author that does not read makes the issue untrusted.

**Tool calls**
1. Grepped boardengine for `writeLockFile` and `ensureBoardIgnores`, to learn whether the board's write section takes the same lock as `commitDirty`.
2. Read `lock.AcquireWriteLock`, to learn whether a second lock from the same process blocks.
3. Grepped `internal/boardengine/replay.go` for write-section calls, to check whether replay would write duplicate events.
4. Grepped `internal/boardcli/intake.go` for comment reads, to check whether import reads comments live.
5. Grepped `fabricengine` for its `claimantOf` calls, to learn what replay does with a path no replayer claims.
