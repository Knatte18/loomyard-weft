# Relay drops a halt line whose escalated round is already decided

A run-watch line saying a run is halted at a review escalation could reach the orch after the arbiter had already decided that round.
The orch then acted on a stop nobody was waiting at, and its ruling contradicted the arbiter's accept.

The relay already reads a run's state again before it forwards a review escalation or a run-watch halt line,
and drops the item when the run has left that stop.
That re-read judged the stop by the run's status state alone.
Between the arbiter recording its circling decision and the review row running again, the status still reads `awaiting`,
so a halt line handed in that window went out.

What changes:

- `shedadapters.DecidedEscalation` reports whether a review run directory's latest round is escalated and holds a circling decision, settled or not.
- `relayengine.RunStatus` gains `EscalationDecided`, and the relay's settled-stop check treats a run awaiting at such a round as having left the stop.
  Both a run-watch halt line and a review or budget escalation post or notice about it are dropped, with the same hub event as any other drop.
- The dobby's run-state read (`pairRunState` in `internal/beamcli/dobbyrelay.go`) fills the new field for a run awaiting at a Bouncer row.
  A decision file or escalation record that does not read is an error there, so the item goes out unjudged, as before.
- The relay's package doc and `docs/overview.md` describe the added drop.

## Design decisions

- A recorded decision counts whether or not it is settled.
  The Bouncer marks an accept `settled: true` only when the row runs again, seconds after the arbiter's resume;
  the line in the reported case went out in between, so checking `settled: true` alone would not have stopped it.
  A pending continue likewise means the round is decided and its resume is due.
- The dropped item is replaced by nothing rather than by a line naming the arbiter's decision.
  The arbiter's own records already show the settle, and a drop keeps the orch's mail to stops that still await it.
- The check sits in the relay, which now forwards run-watch lines, rather than in the run watch itself.
  The relay already re-reads the run just before the forward, which is the latest point the decision can be seen.

## Merge danger

**Door:** two-way
**Blast radius:** relay
