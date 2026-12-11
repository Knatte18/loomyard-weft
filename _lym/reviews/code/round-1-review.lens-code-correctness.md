```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changes to `watcher.go` `tick`/`restartOnTurnEnd` paths and the new test.

What I checked, by function or branch, with the case I ran and whether it is correct:

1. `tick`, the save at watcher.go:370-374 fails in idle with a usage-limited turn end. Case: `readingChanged=true` and `save` returns an error. It returns before line 375, so `w.cursor` stays at its old value. The next tick: `LoadState` loads the old state, `ReadEvents(w.cursor)` returns the same events, and `ContextTokens`, `UsageLimit`, `CompactedSince` and `recordUsageLimit` run again, then `save`. Correct.
2. `tick`, memory changes made before the failed save, run twice:
   - `w.compactedAt` is assigned again from a fresh evaluation. The baseline on disk did not change, so the boundary comes out the same. Correct.
   - `w.newest` is set to the same event. Correct.
   - `w.seen` is untouched in idle (line 349), and `readingChanged` is only true in idle (line 309). So no duplicate turn ends. Correct.
   - `w.newestRead` is reset to the second tick's `now`, which pushes the idle grace back by one tick interval. That delays a trigger and starts nothing early. Correct in effect; see L2.
   - `UsageLimitAt` is recorded at the second tick's `now`, not the first's. It is off by one poll and harmless. Correct.
   - The info lines "compaction boundary found" and "stopped on a usage limit" are logged a second time. Cosmetic only. Correct.
3. `tick` with `readingChanged=false`: idle with no turn end, or a non-idle phase. Case: there is no save, and the cursor moves at line 375 as it did before. In a non-idle phase `w.seen` gets the turn ends once, since the cursor moves in the same tick. Correct.
4. `tick`, error returns before line 342 (`ContextTokens`, `UsageLimit`, `CompactedSince` failing): the cursor was not moved before the change either. Unchanged and correct.
5. `tick`, `save` returns `errStrandReplaced`: the cursor stays put, `Tick` swallows the error by design, and the next tick runs `initCursor` for the new strand. Correct.
6. `tick`, saves after line 375 (`releaseHold`→`creelFailed`, `retryFreshLaunch`, `toIdle`, `enter`, `tickIdle`): the state built from the events was already saved at line 371. The `LastInjectionOffset` and `PhaseEventsOffset` writes read `w.cursor` after line 375. Correct.
7. `tick` → `releaseHold` fails after line 375 when `limitEnded` is true: the limit clear is already on disk and the cursor has moved. No state is left inconsistent. Correct.
8. `restartOnTurnEnd`, ask error (`SwitchAccountOnLimit` or `RefusedResume` fails): it returns `restarted=false`, and the tick goes on to save and move the cursor. Correct.
9. `restartOnTurnEnd`, `wanted=false`, then the later save fails. On the retry `SwitchAccountOnLimit` runs again for the same turn end:
   - `recordBlocked` keeps a block already stored for a later time (accountswitch.go:22). The repeated block is idempotent.
   - The pick gives the same answer unless an account became free, and a restart then is correct.
   - `RefusedResume` only reads, so it gives the same answer.

   No limit is lost and none is doubled. Correct.
10. `restartOnTurnEnd`, the restart fails (`restarted=true`, `ended=true`): it saves `WatcherExit` and the watcher ends. The cursor no longer matters. Correct.
11. `restartOnTurnEnd`, the restart is dropped with the same strand. This happens when `restartForWatcher` finds the strand unlisted (watch.go:249). The next tick's `StrandPresence` sees it down and `strandNotLive` ends the watcher. So there is no repeated ask or restart loop. Correct.
12. `restartOnTurnEnd`, the restart is followed onto a new strand: the next tick runs `initCursor` for the new strand, so the old cursor is never read. Correct.
13. The comment at watcher.go:342: no error point sits between it and the memory commits at lines 343-358, and the cursor only moves after the save. Accurate.
14. The comment at watcher.go:360: on the failed-restart path, `restartOnTurnEnd` saves this tick's `st`, including the stored reading, any new compaction baseline and `WatcherExit` (restart.go:87-88). That contradicts "nothing of this tick's state … is kept". Not correct; see L1.
15. `TestWatcher_UsageLimitSurvivesAFailedSaveOfTheTickThatReadIt`: on tick 2 the first write is the save at line 371:
    - `ownerTick` returns early because `w.owner` is nil (owner.go:49).
    - `initCursor` is skipped because the watcher is already started.
    - `recordSessionID` does not save, because the fake's session id is empty.
    - The lock file already exists from `SaveState` in `newWatchEnv`.

    So the read-only directory fails exactly the save that matters. On the old code tick 3 reads no events and `UsageLimitAt` stays zero, so the test fails without the change. Correct.

Findings:

- **L1 — LOW, consistency, internal/orchengine/watcher.go:360.** The rewritten comment says that after a restart "nothing of this tick's state, its cursor included, is kept". But the failed-restart path saves this tick's `st`, which holds the reading, a compaction baseline and `WatcherExit`. Evidence: restart.go:83-88, where `st.WatcherExit = ...; return true, true, w.save(st)`.
- **L2 — NIT, consistency, internal/orchengine/watcher.go:348.** On the retry after a failed save, `w.newestRead` is set to the second read's time. That contradicts the field's doc "When newest was first read" (watcher.go:152) and restarts the idle grace by one tick. There is no functional harm, since it only delays a trigger.

Tool calls:
1. `grep ownerTick` in internal/orchengine/owner.go: to confirm `ownerTick` saves nothing when no owner is told. That decides which call fails in the new test's failing tick, and my context held only the saves inside `ownerTick`, not its nil guard.

I created no throwaway repositories.
