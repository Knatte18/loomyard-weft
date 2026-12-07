# The dobby nudges a stalled row's agent and reads the reply itself

Under full autonomy, a piecer sent to a stalled run nudged the run's agent through creel
and then read the creel journal for the reply, so an agent was spent on a post and a lookup.
For idle and row-overrun stalls, the dobby now sends that nudge and reads the reply in Go before a piecer takes the stall.

## What changes

- When the chase of such a stall falls due and a piecer could take it, the dobby asks the run's agent with the newest
  activity for its state. The question is sent under the dobby's program name and tagged with the run.
- On each later probe tick the dobby reads what came of the question, and the stall waits ten minutes,
  net of machine sleeps and pauses, for the run to move.
  A question that creel records unanswered or returns ends the wait at once.
- A run that leaves the row visit after the nudge, before its stall goes on, records a `lym-settle` event.
  The event is batched as `beam.orch_wake_batched` decides, or else the orch gets a `[dobby nudge]` line.
- A stall that still stands goes on to the piecer, or to the orch, with a line ending in the reply or the lack of one.
- `stopclass` gains the action row `nudge-await`, which answers lym at `full` and none at `off` or `halts`.
- `creelcli.GoClient.ReplyOutcome` reads a posted message's outcome through the existing wait-reply verb
  with a two-second bound.
- The dobby's creel seams, including the existing open-questions one, are wired in `beamcli/dobbycreel.go`.
- The piecer's prompt, the orch role files, `docs/overview.md` and the `dobbyengine` package doc describe the step.

## Design decisions

- The reply's text is not classified. Only the run leaving its row visit settles the stall;
  otherwise the reply is quoted for the piecer or the orch to weigh.
  Fresh agent activity settles nothing, since reading or answering the nudge is itself activity.
- A row visit gets one nudge. `KnockOffState.Nudge` keeps it across a re-exec and a pause,
  and a later stall at the same visit goes on with that nudge's outcome once its wait has ended.
- A nudge already sent is waited out and reported if the run's autonomy level drops to `halts`.
  A drop to `off` discards it with the rest of the run's knock-off memory.
- Only idle and row-overrun chases are nudged first.
  The quiet run notice and the other stall kinds can still reach a piecer that nudges and reads the journal itself.
- The ten-minute wait is a constant, not a config key.

## To check by hand

- The autonomy table in `docs/overview.md` must carry the `nudge-await` row as `stopclass` renders it,
  or `TestOverviewAutonomyTable_MatchesTheRenderer` fails.
- `carryNudge` in `internal/dobbyengine/nudge.go`: the agent's own activity on reading or answering the nudge
  must not record a `lym-settle` while the run is still at the same row visit.
- `nudgeTakesStall` in `internal/dobbyengine/nudge.go`: a piecer can still nudge and then read `lym creel log`
  for every stop the dobby does not nudge first. This stays as it is in this change.
- No test covers a pause during the nudge's wait or an autonomy level drop while a nudge stands.
- The dobby tests fake both nudge seams, and the change adds no test of `beamcli/dobbycreel.go`
  or `GoClient.ReplyOutcome` against a creel daemon.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
