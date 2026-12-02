```yaml
lens: bound-breaker
outcome: reported
```

Claims attacked — held or broken:

- D6: notes filed while the prime was below `full` are held when `full` returns — **broken** for a note on a beam already at `full` (finding 1), and when the dobby was down (finding 7).
- D8: a pulled board write meets no dirty event file that write did not leave — **broken** (finding 2).
- D8: an append outside the write section commits its line in the same lock hold, staging the event file alone — **broken**, no fabric verb can (finding 3).
- D9 / support-log Turn 3: a board change lost on replay gets an event — **broken** for the commonest replay paths (finding 4).
- D7 bound: the orch acts only on a line creel stamps `<shortname>:DOBBY` — **weaker than stated** (finding 5).
- D5: no outsider text lands unmarked — **broken** when the verdict write into the intake record fails (finding 6).
- D9: `configengine` imports no `hubevents` because fabric imports `configengine` — **held**: `go list -deps ./internal/fabricengine` lists `configengine` and no `shuttleengine`; the extra config writers are above fabric.
- D5: every GitHub read runs before the board lock — **held**: `internal/boardcli/intake.go:322-332` reads issue and comments before `ImportIssue`; the upsert path makes no read.
- D5/D1: import judges trust from the same read that fetched the text — **held** for the `GetIssue` + `ListIssueComments` pair.
- D8: an append outside the write section waits at most 5 s — **held** as a bound (no deadlock, only a dropped line).
- Constraint: an older build replays a commit with an unclaimed path through today's fallback — **held** (`internal/fabricengine/replay.go:680-684` replays by entry only when every path is claimed); an older build never writes the event file, so its own commits stay fully claimed.
- D3: a re-exec inside the interval lists nothing — **held** via the state-record stamp.
- D5: an upsert naming an issue leaves it open, but nothing imports it twice — **held** (`internal/boardcli/intake.go:203` skips recorded issues; `internal/boardengine/intake.go:122` makes a repeat import a no-op).
- D1: an author that does not read makes the issue untrusted — **held**.

Findings:

1. BLOCKING, design, `_lym/discussion/decision-record.md:155-159` (D6). Bug notes on a beam already at `full` are not held when the prime reaches `full`. D6 defines a bug note by its own chain via `LookupAutonomy` and records every tick's bug notes at every level, so a note under a `full` beam is already a bug note on the last tick while the prime sits at `true`; the "created before the last tick and was no bug note on it" rule does not hold it. Counterexample: prime at `true` for three days, beam B at `full`, runs file 6 bug notes under B; the prime switches to `full`; all 6 are unseen and unheld, listed `new`, every one older than 24 h `due` at once, and the orch bundles and releases them unattended. D6's rationale says the held set "keeps a backlog from turning into tasks when `full` is switched on" — this is that backlog. Evidence: decision-record.md:150-158; `internal/dobbyengine/tasksetting.go:114`.

2. MEDIUM, design, `_lym/discussion/decision-record.md:210-215` (D8). "A pulled board write meets no dirty event file that write did not leave" breaks across processes: the write section saves, renders, spawns the pusher and releases the lock before anything commits, so its event line stays dirty until the pusher's `commitDirty`. Counterexample: process X's `lym board upsert` leaves an uncommitted line; another machine's dobby pushes an event-only commit; process Y's landing `SetStatusPushed` runs `PullThenCommitWritten`, whose fast-forward or replay touches the dirty event file → `BoltSkipDirty` refusal of the done mark, on a file Y's write did not leave. Event-only commits from dobby, config and loom move origin's event file far more often than board writes moved board.json, widening today's window. The failed-commit case also leaves the line dirty with nothing scheduling a commit. Evidence: `internal/boardengine/board.go:196-222`, `internal/boardengine/sync.go:70-85`, `internal/fabricengine/bolt.go:194-210`, `internal/fabriccore/boltpull.go:152-161`.

3. MEDIUM, design, `_lym/discussion/decision-record.md:212-213` (D8). No fabric verb can take the lock with `AcquireWriteLockWithin` and commit the event file alone in the same hold. `Bolt.CommitWritten` takes the board write lock itself with an unbounded `lock.AcquireWriteLock` (`internal/fabricengine/bolt.go:52-57,74-85`); `gofrs/flock` opens a new handle per `flock.New` (`internal/lock/lock.go:35,69`), so calling it while holding the lock from `AcquireWriteLockWithin` blocks the process on its own lock forever. `Bolt.Commit` runs `StageAllAndCommit` (`internal/fabricengine/recordsgit.go:290`), staging the whole tree. `hubevents` may not run git itself (`PATTERN-fabric-boundary`: only `fabricengine` runs git on weft). The decision rests on an unnamed fabric seam: a scoped commit under a caller-held lock, or a bounded lock wait.

4. MEDIUM, design, `_lym/discussion/decision-record.md:240-243` (D9). Loss events only for "a pull `boardengine` runs" (`writePushed`, `ownerset`). The commonest board replay is the pusher's after a rejected push: `syncBoard` → `Bolt.Push` → `retryBoltPush` → `replayBolt`, which only logs (`internal/fabricengine/pushclassified.go:1117-1157`, `logReplay` at `:1185`). The dobby's `pullBolt` (`internal/beamcli/dobbydeps.go:1056`) only logs too. Counterexample: machines A and B set the same entry's profile; A's pusher is rejected and its replay loses A's value; no event, so the record still shows A's change as done. support-log.md:43 says this was fixed, but the fix misses its main path.

5. LOW, design, `_lym/discussion/decision-record.md:178,194` (D7 bound). The sender check rests on creel's program stamp, which `resolveSender` grants more widely than the bound says: to any orch pane's claim (`internal/creelengine/identity.go:76-82`); to any Linux process outside every strand pane, such as one detached with `setsid` from a strand (`:93-94`); off Linux from the environment alone (`:65-66,121-127`). D7's bound states none of this, so it overstates what `<shortname>:DOBBY` proves.

6. LOW, design, `_lym/discussion/decision-record.md:131-135` (D5). Each read "writes its verdicts into the intake record", but D5 neither orders that write before the output nor refuses the read when the write fails; it refuses only on a failed trust read. Counterexample: `lym board intake list --full` prints an outsider comment, then the record update fails on its lock; the strand's next upsert reads a record with no untrusted issue and writes an unmarked note.

7. LOW, design, `_lym/discussion/decision-record.md:157` (D6). "Created before the last tick" misses notes filed while the dobby was down. Counterexample: dobby stops (machine asleep or dobby down) with the prime at `true`; notes are filed; the prime is set to `full`; the dobby restarts. The notes were created after its last recorded tick, so they count as `new` instead of held, though filed below `full`.

Tool calls:
- `internal/lock/lock.go` flock kind, unclaimed-path replay in `internal/fabricengine/replay.go`, and loss handling in `replayBoltOntoUpstream` — the manifest had only lock signatures, not replay's claim logic or the push replay's outcome handling.
- `internal/fabricengine/replay.go:450-470` and `:672-695` — to test the Constraint's unclaimed-path fallback claim, which the manifest lacked.

No throwaway repositories created.
