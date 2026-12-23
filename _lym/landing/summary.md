# Show live agents and paused runs, and turn scribe's reminder off

Three changes to what a session's viewer sees and what a Claude session starts with.

**A new agent window takes a viewer off the untouched shell window.**
It used to take the viewer only for a focused strand or while the session followed the run,
and never for a strand started with `--focus=false`.
A terminal attached before the first agent could therefore stay on an empty shell while the agent worked.
Now a viewer who stands on the shell window and typed nothing there is moved, whatever the follow state and `KeepViewer` say.
`KeepViewer` still leaves a viewer on another agent's window where they are, as it does one who typed in the shell.
A new agent window also takes a viewer who is on the `paused` window below.

**A paused run gets its session and window back when the hub starts.**
After a machine or tmux restart, a paused or held run had no reed session until its pause lifted, so nothing showed it.
A dobby that starts now restores the session of each run paused before it started,
and opens the run's terminal window under the same rules as a resume.
The session gets a visible window named `paused`, marked `@lym_paused`.
It runs the new `lym tender held`, which prints the pause with its reason and the command that lifts it.
The verb prints a new line when the pause changes, and ends when nothing covers the worktree, which closes the window.
No agent starts before the pause lifts.

**Scribe's session reminder is off in every Claude session lym launches or resumes for an agent.**
Every launch, resume and open line of the Claude engine sets `SCRIBE_NO_SESSION_REMINDER=1`.
`lym claude run` and `lym claude login` are left out:
they start the operator's own session, which gets no skill list from lym, so it keeps scribe's reminder.
The variable has an effect once the scribe plugin reads it.
The plugin should change only after this is deployed, or launched sessions load the skills twice until then.

## Design decisions

- On Linux, "typed nothing" is read from the shell pane's terminal device:
  its access time moves only when the shell reads input.
  This needs no keystroke hook and no state of its own.
- The `paused` window is not a strand, so a resume never replays it and a reconcile never ends it.
- The restore runs until it succeeds once per run in each dobby process, a re-exec's included,
  so a re-exec also restores a paused run whose session was taken down by hand.
  A session with a live strand or an open `paused` window is left alone.
- The line a held process prints now also names lym's own reason for a pause.

## Known limits

- Windows records no input time for a terminal, so this change never moves a viewer off the shell window there.
- Input typed within about 8 seconds of the shell's start may not count as typed.
- A shell that queries its terminal at startup reads as typed in, so its viewer stays.
- Parked runs, runs held by an adopt and runs another machine owns get no `paused` window.
- The restore waits for the dobby's catch-up from origin.

## To check by hand

Pause a run, restart the machine and start the hub.
The run's terminal window should open on the `paused` window with the reason,
and `lym tender resume` should close that window and bring the agents back.
No test covers the reopening of a paused run's terminal window.

## Merge danger

**Door:** two-way
**Blast radius:** sessions
