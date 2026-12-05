# Leaving the orch with Ctrl+C twice ends only the orch, and bringing it back is awkward

`orch-exit-stops-or-relaunches` · Task · feature, orch, reed · running · Code-Burler-Review

## Seen (operator, 2026-12-05)

To end a hub the operator typically leaves the orch session with Ctrl+C twice.
That ends the orch alone: the tmux server, dobby and every other strand of the hub keep running, and getting the orch going again is awkward.

## Operator decision (2026-12-05)

The orch watcher sees the orch session end and acts on which orch it was.

- **A beam's orch:** ending it ends the beam: the beam's dobby stops, and so does every strand and process of that beam.
- **The prime's orch (P0):** ending it must not take the prime's dobby down by accident, but it must be possible.
  The watcher relaunches the prime's orch from its last handoff,
  and that relaunched orch tells the operator how to stop the whole hub, as `lym area stop` does, should that be the aim.
