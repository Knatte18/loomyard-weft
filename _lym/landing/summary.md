# Resume the orch's session when it is left in its pane

Leaving an orch session in its pane, as with Ctrl+C twice, makes its watcher relaunch it.
That relaunch started a fresh session from the last handoff, so an operator who left the orch to restart it on changed settings lost the conversation.
The relaunch now resumes the recorded session, in the prime and in a beam.
It launches fresh from the last handoff only when this machine holds no transcript of that session.

## Design decisions

- The exit relaunch takes the same resume path as `lym beam start`: `relaunchAfterExit` calls `restartForWatcher` with `fresh` false.
  A resume that fails for any reason but a missing transcript ends the watcher, as other failed watcher restarts do.
- The exit note, which tells the operator how to end the beam and the hub, now joins a resume's restart prompt as well as a fresh launch's.
  The new `launchNote` type (`internal/orchcli/launchnote.go`) says per note whether a resume carries it.
  Other notes still reach only a fresh launch.
- The exit note's stencil (`orch-template-exit-relaunch.md`) no longer says the session was relaunched from the last handoff.
- `relaunchAfterExit` takes the beam slug as a parameter, so a test can drive it.
  The watch command reads the slug when it relaunches an exited orch.
- A session that ends within a minute of its launch is still not relaunched.

## To check

- Not run: leaving a live orch with Ctrl+C twice and seeing it come back with its conversation and the exit note.
  The new test, `TestRelaunchAfterExit_ResumesTheSessionWithTheExitNote`, drives the relaunch against a fake session starter.
- The exit note is lost when the resumed session refuses the resume only at its first turn end.
  The watcher then restarts it through `OrchRestart.Fresh` (the `relaunch(true)` closure in `internal/orchcli/watch.go`), which passes an empty `launchNote`.
- The comment above the `exited` closure in `internal/orchcli/watch.go` says a watcher that finds another one running needs no worktree list.
  That is wrong on a hub with a recorded shortname: `orchAgentName` calls `beamSlug`, which reads the prime's name, before the watcher runs.

## Merge danger

**Door:** two-way
**Blast radius:** orch
