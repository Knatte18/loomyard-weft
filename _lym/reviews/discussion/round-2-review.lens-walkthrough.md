```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens — decisions walked, case used, purpose met or not:

- D1 — issue #5 by the token's login with one outsider comment → author reads mark it untrusted. Purpose met.
- D2/D3 — dobby under `full`, listing #5 (trusted) and #6 (outsider) → agent starts over #5 only. Purpose met for this case; broken when an open trusted issue is already recorded on the board (finding 3).
- D4 — report ends `done` → dobby stops the strand, records `failed`, posts `[dobby intake]`, then clears the record. Purpose met.
- D5 — verb-started strand over #5 (trusted) and #6 (outsider) → upsert naming #5 is marked; import of #5 is marked; a dobby-started strand whose #5 gains an outsider comment before `list --full` marks its note. Purpose met.
- D6 — first triage tick holds every current bug note; a new bug note is listed `new`, then `due` after 24 h. Purpose met for a prime-level switch; broken for a note under a beam already at `full` (finding 2).
- D7 — line lists A (`due`) and B (`new`) in one package → orch reads both, merges B into A, re-reads A, promotes darn solid, releases. Purpose met.
- D8 — dobby chase event: lock taken with bounded wait, line appended, then "commits its line in the same hold, staging the event file alone" — no fabric verb does that step (finding 1). The write-section case rides `commitDirty` and meets its purpose.
- D9 — machine A's write section sets X's status; A's pusher push is rejected and replays onto B's tip, losing A's value → only a log line, no event (finding 4). Config set case: purpose met.
- D10 — `--since 8h` groups events by entry. Purpose met.
- D11, D12 — purpose met.

Findings:

1. MEDIUM, design — `_lym/discussion/decision-record.md:212-214` (D8). An append outside the write section holds the board lock through `lock.AcquireWriteLockWithin`, then must commit only the event file, but fabric has no verb for a scoped commit under a lock the caller already holds: `Bolt.CommitWritten` takes the board write lock again with a blocking `lock.AcquireWriteLock` (flock is per open file, so the process blocks on its own lock), and `Bolt.Commit` stages the whole tree. The record names neither the new fabric seam nor that `CommitWritten` cannot be used. Evidence: `internal/fabricengine/bolt.go:52-57,75-84`, `internal/fabricengine/recordsgit.go:290`, `internal/lock/lock.go:31-40,62-79`. Fix: in D8 name the commit seam fabric gains (a scoped commit taking a held lock, or one that waits a bounded time itself) and state that `CommitWritten` is not used.

2. MEDIUM, design (F4's area) — `_lym/discussion/decision-record.md:154-158` (D6). A bug note filed under a beam at `full` while the prime sat at `true` is a bug note on every tick (its chain resolves to `full`), so the "no bug note on the last tick" rule doesn't hold it when the prime returns to `full`; it is listed `new`, or `due` at once if older than `beam.triage_wait_h`. That backlog turns into tasks on the prime's switch, against D6's rationale and this round's focus. Evidence: D6 record lines 150-158, 172; `internal/dobbyengine/tasksetting.go:114`. Fix: in D6, also hold every unseen bug note created before the first triage tick after a tick on which the prime's own `beam.autonomy` was below `full`, recording the prime's last-tick level in the state record.

3. MEDIUM, design — `_lym/discussion/decision-record.md:84-85` (D3). The dobby's listing doesn't leave out open issues an entry already records. `intakeImport` leaves an issue open and recorded when its close fails; `intakeList` skips recorded issues, so the agent is handed nothing. Each interval then starts a model-cost agent with no work, against D3's bound "the agent spawns only when there is trusted work". Evidence: `internal/boardcli/intake.go:203-205,356-359`, `internal/boardengine/intake.go:122-124`. Fix: in D3, have the listing drop issues the board records (`Board.RecordedIssues`) before it decides to start.

4. MEDIUM, design — `_lym/discussion/decision-record.md:240-243` (D9). Loss events are written only "in a pull boardengine runs", but the common replay of a local board write is the board pusher's push-rejection replay (`syncBoard` → `Bolt.Push` → `retryBoltPush` → `replayBoltOntoUpstream`), which only logs. A board change lost there still shows as done — the case the support log says D9 fixes (existing-paths 4). Evidence: `internal/boardengine/sync.go:41-65`, `internal/fabricengine/bolt.go:118-148,506-519`, `internal/fabricengine/pushclassified.go:1117-1154`. Fix: in D9, have fabric also return the replay's lost and refused changes from `Bolt.Push`, with `syncBoard` appending one event per change after the push returns, under a fresh board lock; or state plainly that pusher losses are only logged and correct the support log's claim.

Tool calls:
- `sed -n 1,110p internal/lock/lock.go` — the manifest had only the signatures of `AcquireWriteLock`/`AcquireWriteLockWithin`; I needed the bodies to confirm a fresh flock is taken per call (finding 1).

No throwaway repository created.
