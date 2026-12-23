# Fix empty shell windows, paused-run windows and scribe's reminder

Three changes to what a session's viewer sees and what a Claude session starts with.

**A viewer no longer stays on the empty shell window.**
A new agent window took the viewer only while the session followed the run, and never for a strand started with `--focus=false`.
A terminal attached before the first agent therefore stayed on the shell.
Opening an agent window now also moves a viewer who stands on the shell window and typed nothing there,
whatever the follow state and `KeepViewer` say.
A viewer on another agent's window stays, and so does one who typed in the shell.

**A paused run gets its session and window back when the hub starts.**
After a machine or tmux restart, a paused or held run had no reed session until its pause lifted.
A fresh dobby start now restores the session, and opens the run's terminal window under the same rules as a resume.
The session gets a visible window named `paused`, marked `@lym_paused`.
It runs the new `lym tender held`, which prints the pause with its reason and the command that lifts it.
The verb prints a new line when the pause changes, and ends when nothing covers the worktree, which closes the window.
No agent starts before the pause lifts.

**Scribe's session reminder is off in every Claude session lym starts.**
Every launch, resume and open line sets `SCRIBE_NO_SESSION_REMINDER=1` beside the variables it already carries.
The variable has an effect once the scribe plugin reads it.
The plugin should change only after this is deployed, or launched sessions load the skills twice until then.

## Design decisions

- On Linux, "typed nothing" is read from the shell pane's terminal device:
  its access time moves only when the shell reads input.
  This needs no keystroke hook and no state of its own.
- When a viewed agent window ends, the viewer already moves to the newest live agent, so that path is unchanged.
  With no live agent left the viewer lands on the shell, and the next agent window takes them from there.
- The `paused` window is not a strand, so a resume never replays it and a reconcile never ends it.
- The restore runs once per fresh dobby start, not after a re-exec.
  It leaves a session with a live strand alone and retries a failed restore on the next tick.
- The line a held process prints now also names lym's own reason for a pause.
- The dobby's two session functions moved out of `internal/beamcli/dobbydeps.go`, which is over the file-length cap.
- The restore has a subtest of its own in `TestParkedRuns`, since no test covered which paused runs a fresh start restores.
  The park-memory subtest there became the last step of the first subtest, with the same assertion.

## Known limits

- Windows records no input time for a terminal, so the viewer stays on the shell there unless the session follows the run.
- Input typed within about 8 seconds of the shell's start may not count as typed.
- A shell that queries its terminal at startup reads as typed in, so its viewer stays.
- Parked runs and runs held by an adopt get no `paused` window.
- The restore waits for the dobby's catch-up from origin.

## To check by hand

Pause a run, restart the machine and start the hub.
The run's terminal window should open on the `paused` window with the reason,
and `lym tender resume` should close that window and bring the agents back.
No test covers the terminal window's reopening for a paused run.

## Merge danger

**Door:** two-way
**Blast radius:** sessions
