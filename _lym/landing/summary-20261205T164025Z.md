# Relaunch an orch left with Ctrl+C; give a beam a stop button

Leaving the orch session with Ctrl+C twice ended the orch alone.
The watcher read the strand as gone and exited, so the tmux server, the dobby and every other strand of the hub kept running with no orch and no watcher, and bringing the orch back took a `lym beam start`.

## What changes

- **The watcher tells an exited session from a removed strand.**
  `orchengine.Session.StrandAlive` becomes `StrandPresence`, which answers `StrandLive`, `StrandExited` or `StrandDown`.
  The production adapter (`orchcli.strandPresence`) reads a strand as exited only when its pane is present on this server and its session ended in it: the pane is dead, or back at the shell it started with.
  A strand reed no longer tracks, one a caller holds for its own relaunch or asked to remove, and one whose pane left the session or is unlisted all read down, and end the watcher as before.
  So `lym orch stop`, `lym beam stop` and the owner hand-over keep their behaviour.
- **An exited session is relaunched, in the prime and in every beam.**
  The watcher calls the new `OrchRestart.Exited`, which `orchcli` wires to `relaunchAfterExit`.
  It relaunches fresh from the last handoff under `start.lock`, through the same `restartForWatcher` path the usage-limit and refused-resume restarts use.
  A strand another bring-up replaced meanwhile is left alone.
  A beam's owner check runs before the relaunch, so a beam another machine now owns is stopped instead.
- **The relaunched orch tells the operator how to stop things.**
  The new stencil `orch-template-exit-relaunch` joins the launch prompt.
  It has the orch tell the operator that leaving it relaunches it.
  For a beam, it names the beam's stop button, `lym beam stop <slug>`, as the way to end that beam.
  For every orch, it names `lym area stop` from a host shell, or the prime's stop button outside an area, as the way to end the whole hub.
  `relaunchOrch` and `restartForWatcher` take the note as a new argument, and `RenderExitRelaunchNote` renders it with the beam slug optional.
- **A beam's status bar gets a stop button.**
  The `reed.buttons.beam` group in both shipped templates gains `stop`, running `lym beam stop {slug}` behind a confirm.
  Before, only the prime's group had a stop button, and it stops the whole hub.

## Design decisions

- **Every orch relaunches; ending a beam is a deliberate act.**
  Ctrl+C twice is too easy to hit to also stop a beam's dobby and runs, so a beam's orch is relaunched like the prime's, and the beam ends only through its stop button.
  That button did not exist, so this change adds it.
- **Relaunch from the last handoff, not by resuming the session.**
  The relaunch clears the recorded session id, so the launch takes the resume stencil pointed at `State.LastHandoff`, else the start stencil.
- **No relaunch loop.**
  A session that ends within a minute of its launch (`exitRelaunchMinUptime`) is not relaunched, and the watcher ends with that reason recorded.
  A failed relaunch ends the watcher the same way.
  Either way, `lym beam start` brings the orch back.
- **Only a present, ended pane relaunches.**
  A pane that sits in another session still runs its session, and an unlisted pane may mean the server itself is going down, as under `lym area stop`.
  Neither is relaunched.
- `StrandPresence` and its constants live in `restart.go` beside the code that reads them, which keeps `watcher.go` under its file-length entry, now lowered to 1462.

## Tests

- `TestWatcher_ExitedSessionRelaunchesTheOrch` covers the relaunch, a down strand, a session that ended too soon, and a failed relaunch.
- `TestRunnerSession_StrandPresence` covers each reed status the adapter classifies.
- `TestRelaunchOrch_RestartsOverTheLiveLimitedStrand` gains a row that pins the note at the end of a fresh launch's prompt.
- The pointer render tests gain the note for a beam and for the prime, and its multi-line refusal.
- The shipped-buttons test now lists the beam's stop button.

## Merge danger

**Door:** two-way
**Blast radius:** orch
