```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already write, reset or read the state D2–D9 introduce.

**Findings**

1. **BLOCKING — D8/D9: event append inside the board write section deadlocks.**
   - D9 writes the board's event from inside the board's write section.
   - D8 says an append takes the board's write lock.
   - `boardCriticalSection` already holds that lock: `flock.AcquireWriteLock` on `fabricengine.BoltLockPath(b.boardPath, writeLockFile)`, `internal/boardengine/board.go:112-116`.
   - `internal/lock` is an OS file lock taken through a fresh `flock.Flock`. A second acquire from the same process on a new descriptor blocks on the first.
   - Every board write would hang. The record needs an append for callers that already hold the lock, or the board's event written after the section releases it.

2. **MEDIUM — D8: the event replayer is needed on every Bolt commit, not only to replay the event file.**
   - `internal/fabricengine/replay.go:670-700` replays a commit by entry only when every path in it has a claimant (`len(commit.Claimants) == len(detail.Paths)`). Otherwise the commit takes the unclaimed fallback.
   - `commitDirty` stages Bolt's whole tree. From now on, nearly every board commit carries the event file too.
   - Until the replayer is registered in every process that pushes Bolt, almost every board commit loses its by-entry replay. That includes `lym loom pusher --board`, the dobby's `PullBolt`, `lym board sync`, and test binaries through `boardkit.InstallReplay`.
   - A Bolt path nobody claims (a hub-wide `_lym/config` edit, `.gitignore`) that shares a commit with the event file still drops the whole commit off the by-entry path. That is not new, but it gets more frequent.
   - The Constraint says the replayer must exist "before any line is written". It should also say it must be registered wherever the board replayer is.

3. **MEDIUM — D5: the `outsider_text` mark is lost on board replay unless it joins the board replayer's field table.**
   - The board replayer merges by a field table, `internal/boardengine/replay.go:~190-200` (`labels`, `issues`, …). A field missing from the table is not merged, so a mark set on a local commit is dropped when origin has moved.
   - In that case a marked note reaches D6/D7 unmarked.
   - The upsert allowlist (`UpsertTask`: "field validation (allowlist)") must also keep the field out of payloads, or an upsert could clear it. D5 says only "no verb clears".
   - The record should name both: the replay field table merges the mark as sticky (true wins), and the field is not settable through upsert.

4. **MEDIUM — D9: the board replayer's lost or refused changes still leave their event lines.**
   - D9 writes the board's event at commit time in the local write section.
   - On a diverged push the board replayer can report a change "lost" or "refused" (the same model as `heddleengine` `Replay`). The event replayer still lands that change's line.
   - The record then shows a promotion, release or merge that origin never got. The digest (D10) would report it as done.
   - The record should say how a dropped board change shows in the event record, or bound D8's claim.

5. **MEDIUM — D9: the interactive config editor bypasses `configengine.Set`.**
   - `lym config <module>` with no `--set` edits through an editor and writes a staging file directly (`internal/configcli/hubwide.go:470`). Only `--set` and `--unset` go through `configengine.Set` and `Unset` (`configcli.go:211-221`).
   - The operator's and the orch's editor changes then make no event. That breaks the entry's "every verb that … changes config writes its line".

6. **LOW — D9: automatic config writers will flood the record or mislabel the actor.**
   - `configengine.Set` is also called by `dobbyengine/reinterpret.go`, by hubreconcile's walk and by `claudeengine/accountmigrate.go`. Each would write events whose actor is the calling strand or `operator`.
   - The record should name the actor for these program-made writes, or leave them out.

7. **LOW — D6: the seen set is per machine, so an owner-machine move drops notes from triage.**
   - The seen set and due marks live in the dobby's state record under the worktree's `.lym/beam/`.
   - When the prime's owner machine changes, the new owner's dobby has no set and seeds it with every bug note on the board. Notes that were unseen or not yet due on the old owner then stay with the operator.
   - The record's seeding rule covers only a first run, so this is unstated.

**Paths traced, per decision**
- D2 intake record (prime `.lym/beam/`), concluded by the dobby. A re-exec of the dobby reads it again: survives. The verb's live-strand check reads it right.
- D3 and D6 state-record fields through `UpdateState` and `recordStart` on re-exec: survive. On an owner-machine change: breaks (finding 7).
- D5 mark through upsert (survives only if the allowlist excludes it), merge (carried per D5) and board replay (breaks, finding 3).
- D5 intake-role guard, next to `IsRunAgentSession` and `checkTaskCreation` in the write section: survives. The `writePushed` writes (done, claim, owner) never come from the intake strand.
- D8 append under the board lock:
  - within a board write: breaks (finding 1);
  - against `commitDirty` and the pusher: survives;
  - against Bolt replay: survives only with the replayer registered in every Bolt-pushing process (finding 2).
- D8 prune in the writer against the other machine's appends through by-id replay: survives.
- D9 sources:
  - the board section: deadlock (finding 1);
  - replay drops: misreads (finding 4);
  - config editor: missed (finding 5);
  - reinterpret and hubreconcile: floods (finding 6);
  - the loom, tender and Slack verbs, and `sheddriver` settles: nothing found that undoes them.
- D11 hub settings table read through `BeamModes` from the prime's resolved config: survives.

**Tool calls**
- Read `ensureBoardIgnores` and grepped `replay.go` for the board write section. I needed to know whether Bolt ignores the new file and whether board replay re-enters the write section; my context lacked both.
- Read the board's lock acquisition and `internal/lock`'s lock type, to check whether the lock is reentrant within one process.
- Read `fabricengine/replay.go`'s handling of unclaimed paths. My context had only the replayer interface, not how a mixed commit is treated.
- Read the board replayer's field table, `configcli`'s write paths and `UpsertTask`'s doc, to check how a new entry field is merged and which config writes bypass `Set`.
