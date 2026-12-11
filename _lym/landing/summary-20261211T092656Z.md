# Carry the exit note into the orch's fresh restart after a resume refusal

When the operator leaves the orch session in its pane, the watcher relaunches it and joins a note telling the operator how to end the beam and the whole hub.
The relaunch resumes the recorded session.
When the session refuses that resume only at its first turn end, the watcher restarts it fresh,
and until now that fresh restart carried no note, so the orch came back without it.

## What changes

- `orchengine.State` gains `ExitRelaunch` (`exit_relaunch`).
  It is true when the session the state records was launched with the exit note.
  Because it lives in the persisted state, it survives the watcher's re-exec onto a new binary, which a variable in the watcher process would not.
- `ResetForFreshLaunch` keeps the field, as it keeps `SessionID`, and the caller sets it for the session it launched or bound.
  Keeping it matters for the watcher's own reset onto the same strand, which must not drop the mark of the session it still watches.
- `relaunchStrand` records the mark from the launch note,
  so the exit relaunch sets it, and every other launch, a `lym beam start` relaunch included, clears it.
  Adopting a strand another run launched clears it too.
- The watcher's `Resume` and `Fresh` restarts check the mark.
  For a marked session they render the exit note through the new `restartExitRelaunched`:
  a fresh launch joins it to its prompt, a resume's prompt carries none since the resumed conversation already holds it,
  and either keeps the mark on the new session.
  An unmarked session restarts exactly as before.

## Design decisions

- The mark carries through every watcher restart of a marked session, not only the fresh one after a refused resume.
  A usage-limit or tenting resume of such a session keeps it,
  so a later refusal of that resume still brings the orch back with the note.
- Reading the beam slug fails the restart, as it already does for the exit relaunch itself; the beam slug is read only for a marked session.

## Tests

- `TestRelaunchAfterExit_ResumesTheSessionWithTheExitNote` checks that the exit relaunch records the mark,
  and gains a row where a fresh restart of the relaunched session carries the note and keeps the mark.
- `TestRelaunchOrch_RestartsOverTheLiveLimitedStrand` seeds a marked state and checks that a launch without the exit note clears the mark.
- `TestResetForFreshLaunch` checks that the mark survives the reset.

## Merge danger

**Door:** two-way
**Blast radius:** orch
