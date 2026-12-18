# Drop halt lines for an escalated round that already holds a decision

A run whose escalated round holds a recorded circling decision still reads as awaiting until its row runs again.
A run-watch halt line saying the run awaits at the Bouncer row misleads its reader once that decision is on record.
The relay now drops such a line.

## What changes

- `shedadapters.DecidedEscalation` reports whether a run directory's latest round is escalated and holds a circling decision, settled or not.
  A run directory with no round, or a latest round with no escalation record, is not decided.
  A malformed escalation record or decision file comes back as an error.
- `relayengine.RunStatus` gains `EscalationDecided`.
  `Relay.settledStop` now treats a run-watch halt line as settled while its run awaits and `EscalationDecided` is set, so the line is dropped.
  Escalation posts and notices are not judged by the decision, so an arbiter's hand-back still reaches the receiving session.
- `pairRunState` in `internal/beamcli/dobbyrelay.go` fills `EscalationDecided` for a run awaiting at a Bouncer row, from the row's review directory.
  A recipe or decision that does not read is logged once per slug, with a recovery line when it reads again, and leaves the round undecided.
  That keeps the line going out, as every state that does not read already does.
- `docs/overview.md` and the `relayengine` package doc describe the new drop.

## Design decisions

- Any recorded decision drops the halt line, `settled: false` included.
  The run's status shows the resume only once the row runs again, so a halt line for a round with a decision is stale either way.
- Only run-watch halt lines are dropped on the decision.
  The escalation post stays, because an arbiter that handed on is exactly what the receiving session must hear.
- `pairRunState` now returns early when the status does not read or does not exist, instead of building a reading from a zero status.

## To check

- `TestPairRunState_ReadsWhetherTheEscalatedRoundOfAnAwaitingBouncerHoldsADecision` covers the read, and `TestRelay_DropsAForwardWhoseRunLeftItsStop` covers the drop with a stubbed state.
  No test in the diff covers both together.
- Run a halted review escalation with a recorded decision end to end, and confirm no halt line reaches the receiving session while the escalation post does.

## Merge danger

**Door:** two-way
**Blast radius:** relay
