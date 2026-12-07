# The dobby nudges a stalled row's agent and reads the reply itself

Under full autonomy, the chase of an idle or row-overrun stall went straight to a piecer.
The piecer nudged the agent holding the row through creel and then read the creel journal for its reply,
so a cold agent was spent on a post and a lookup.
The dobby now sends that nudge itself and reads the reply in Go before any piecer starts.

## What changes

- `stopclass` gains the action row `nudge-await`: the dobby nudges the agent holding an idle or overrun row and reads its reply,
  before a piecer or the orch takes the stall. It answers lym at `full` and none at `off` or `halts`.
- `dobbyengine/nudge.go` holds the step. When the chase of an idle or row-overrun stall falls due, the dobby asks the agent
  that the run notices read with the newest activity on the same probe tick.
  The question goes through the new `KnockOffDeps.Nudge` seam, from the dobby's own program name and tagged with the run.
- On each later probe tick, `KnockOffDeps.NudgeReply` reads what came of the question, and the stall waits
  ten minutes of awake time for the run to move.
  A question that creel records unanswered or returns ends the wait at once. A reply alone does not end it, since the run has to move.
- A stall that ends within the wait records a `lym-settle` event,
  batched as `beam.orch_wake_batched` decides, or else sent to the orch as a `[dobby nudge]` line.
- A stall that still stands goes on to the piecer, or to the orch when no piecer takes it,
  with a line that ends in the reply, or in the lack of one.
- `KnockOffState.Nudge` keeps the nudge of the child's current row visit, so a re-exec does not nudge twice.
  A row visit gets one nudge: a later stall at the same visit goes on at its chase with the first nudge's outcome.
  A pause keeps the record, and leaving the row visit drops it.
- `creelcli.GoClient.ReplyOutcome` reads a posted message's reply, unanswered or returned outcome
  through the existing wait-reply verb with a two-second bound. It returns no outcome while none has come yet.
- `beamcli/dobbycreel.go` wires the two seams and takes over the open-questions seam from `dobbydeps.go`,
  which shrinks and has its file-length ratchet entry lowered.
- The piecer's prompt and the orch's chase file say that such a line already carries the reply,
  so neither reads the creel journal for it nor nudges again for nothing new.
- `docs/overview.md` and the `dobbyengine` package doc describe the step.

## Design decisions

- The step sits in the dobby's chase path rather than in a piecer verb, so an idle or overrun stall that one nudge clears spends no agent.
- The reply is judged by whether the run moves, not by its text: a stall that ends after the nudge is settled,
  and one that stands goes on with the reply quoted for the piecer or the orch to weigh.
- The agent nudged is the run's agent with the newest activity, read in the run notices' read on the same tick, so the chase reads nothing extra.
- The wait is a named constant of ten minutes rather than a new config key, which would add a setting and its reinterpretation.
- The quiet run notice, which opens before the idle stall, is still offered to a piecer at `full`.
  Leaving it to the nudge is filed as the follow-up note `quiet-notice-before-nudge`.

## Tests

`TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall` drives an idle stall at `full` over the dobby's fakes.
It covers four cases: no reply hands the stall to a piecer once the wait ends, a reply is quoted in the piecer's line,
an unanswered nudge hands the stall on at once, and a stall that ends is settled while its row visit is not nudged again.
`TestDecide_ActionRows` holds the new table row.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
