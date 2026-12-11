# Keep the exit note on an orch's restart after a late resume refusal

An orch whose session ends in its pane is relaunched with a note that tells the operator how to end the beam and the hub.
When that relaunch's resume was refused only at the session's first turn end,
the watcher's fresh restart dropped the note, so the orch came back without it.
The fresh restart now carries the note.

## Design

- `orchengine.State` gains `ExitRelaunch` (`exit_relaunch`), which marks a session that came from an exit relaunch.
  It is persisted so that it survives the watcher's re-exec onto a new binary.
  A state file without the key reads as unmarked.
- An `OrchRestart.Resume` or `OrchRestart.Fresh` restart of a marked session keeps the mark.
  A fresh launch joins the note to its prompt.
  A resume's prompt does not, since the resumed conversation normally holds it already.
  The exit relaunch itself still puts the note in either prompt.
  A conversation that began on a restart which could not make the note does not get it on resume.
- The mark is cleared by any other launch or bind, and when the watcher reads a new session id on the same strand,
  as after a `/clear`.
  The first id recorded for a launch keeps the mark.
- On these later restarts, a failure to read the beam slug or render the note is logged and the restart goes on
  without the note.
  The exit relaunch itself still fails when the note cannot be rendered.
- `ResetForFreshLaunch` preserves the field, and a caller that launches or binds a session sets it for that session.

## To check by hand

- `recordSessionID` (`internal/orchengine/watcher.go`) drops the mark when a recorded session id is replaced.
  This relies on a resumed session keeping its id; otherwise the first reading after a resume would drop the mark.
- No test covers the `watchCmd` closure (`internal/orchcli/watch.go`) that passes the watcher's restarts to
  `restartWatchedOrch`.
- A refused resume was not reproduced against a live session.

## Merge danger

**Door:** two-way
**Blast radius:** orch
