# Keep the orch watcher's usage limit when its tick fails to save

The orch watcher's `tick` in `internal/orchengine/watcher.go` advanced `w.cursor` in memory before it saved the state.
`recordUsageLimit` runs only on the tick that reads the turn end,
so when that tick's save failed, the next tick reloaded the state from disk without the limit and read past the turn end.
`UsageLimitAt` stayed zero: the watcher neither held creel deliveries nor typed the wake line when the limit ended,
and it could start a cycle into a session that cannot answer.

The cursor now advances only after the save succeeds.
A tick whose save fails leaves the cursor where it was, so the next tick reads the same turn end again and records the limit.

## Design decisions

- The fix moves `w.cursor = next` below the save; no other ordering in `tick` changes.
  The in-memory updates made before the save (`w.compactedAt`, `w.newest`, `w.seen`) are left where they were.
  The state is saved only when a reading changed, which happens only in `PhaseIdle`, and `w.seen` is filled only outside it,
  so re-reading the events after a failed save adds no duplicate turn ends to `w.seen`.
- When `restartOnTurnEnd` restarts the session, `tick` now returns without advancing the cursor.
  The comment there states that the restart rebinds the state to a new strand or ends the watcher.
- `TestWatcher_UsageLimitSurvivesAFailedSaveOfTheTickThatReadIt` in `internal/orchengine/watcher_usagelimit_test.go` makes the state directory read-only for the tick that reads a limited turn end,
  then checks that the next tick records `UsageLimitAt` and holds the orch.
- `docs/research/bug-hunt-sessions.md` and `docs/research/README.md` list `orch-usage-limit-lost-on-save` as fixed.

## Check by hand

- `restartOnTurnEnd` in `internal/orchengine/restart.go` also returns `restarted` when the restart was dropped because `next.Strand == st.Strand`.
  The cursor no longer advances on that path, so unless the reloaded state names another strand,
  the next tick reads the same turn end and asks `SwitchAccountOnLimit` or `RefusedResume` again.
  Confirm that the dropped-restart case always leaves a state whose strand differs, or that asking again is harmless.

## Merge danger

**Door:** two-way
**Blast radius:** orchengine

The change touches only the order of the cursor commit and the state save in `Watcher.tick`.
A fault there re-reads events the watcher already handled, or skips ones it did not,
which affects usage-limit holds, the wake line, compaction rereads and session restarts of the orch.
