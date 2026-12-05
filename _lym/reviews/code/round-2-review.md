---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "TestWatcher_ExitedSessionRelaunchesTheOrch now has the row AnExitedStrandOfABeamOwnedElsewhereIsStoppedNotRelaunched. It wires WatchOwner after the first tick and asserts done, no exited restart, one stop of e.state().Strand and a WatcherExit of owned by machine there."
  - id: F2
    status: open
    answer: The fix covers the removed strand, whose persisted strand equals the asked one, but not the replaced strand. restartForWatcher returns the persisted state, which names the replacing bring-up's strand. strandNotLive then sees next.Strand != st.Strand and still logs a relaunch naming a strand it never launched.
  - id: F3
    status: resolved
    answer: Both exit-relaunch rows dropped the lym area stop want. The beam row keeps the slug fill check, and the separate prime check keeps the missing beam clause.
findings:
  - id: F1
    carries: F2
    severity: LOW
    class: design
    location: internal/orchengine/restart.go#strandNotLive
    summary: A dropped exit relaunch whose strand another bring-up replaced under start.lock is still logged as a relaunch, naming the replacing strand as the one relaunched; restartOnTurnEnd has the same gap for a dropped usage-limit or refused-resume restart.
    fix: "In internal/orchengine/restart.go, strandNotLive and restartOnTurnEnd cannot tell a relaunch from a drop onto a replaced strand, since OrchRestart's funcs return only the state. restartForWatcher in internal/orchcli/watch.go already logs every drop at Info, and relaunchStrand in internal/orchcli/start.go logs every launch. So reword the Info line each function logs when next.Strand != st.Strand so it holds for both outcomes. Keep the previousStrandGUID and strandGUID fields and keep both return values as they are. In strandNotLive use \"orch: the watcher follows the orch's strand after its session ended in its pane\", and in restartOnTurnEnd use \"orch: the watcher follows the orch's strand after the restart\". Leave the next.Strand == st.Strand drop lines as they are."
---

The range `1ea65bffe..HEAD` makes the change the amended entry asks for.
The watcher tells an exited session from a removed strand,
and it relaunches every orch fresh from its last handoff, beam and prime alike.
The relaunch prompt names the beam's stop button and `lym area stop`.
The beam's stop button, which the parent's entry calls existing but which the shipped templates lacked, is added in both templates.
`lym gate test ./internal/orchengine ./internal/orchcli` passed at tier0: 722 passed, 0 failed.

I checked these paths and found no defect:

- `lym orch stop` and `lym beam stop` remove the strand under `start.lock`, so it reads down and ends the watcher.
- A stop that lands between the watcher's read and its relaunch is caught by the tracked check in `restartForWatcher`.
- `ResetForFreshLaunch` sets `LaunchedAt`, so the one-minute uptime guard reads the relaunched session's launch.
- A strand that is held or retiring reads down, so reed's own relaunch and removal never race the watcher.

### [LOW] A relaunch dropped onto a replaced strand is still logged as a relaunch

**Location:** `internal/orchengine/restart.go#strandNotLive`

**Issue:** Round 1's F2 fix compares `next.Strand` with `st.Strand`.
That catches a removed strand, since `stopOrch` leaves the persisted strand as it was.
It misses a strand that another bring-up, such as `lym beam start`, replaced while the watcher waited on `start.lock`.
There `restartForWatcher` returns the persisted state naming the new strand, and `strandNotLive` logs "is relaunched from its last handoff" with that strand as its own launch.
`restartOnTurnEnd` logs "the restart of the orch's session is done" in the same case.
