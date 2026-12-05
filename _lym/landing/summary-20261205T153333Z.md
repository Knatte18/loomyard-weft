# At full autonomy, a cold piecer takes run notices and operational chases

Under `beam.autonomy: full` every run notice and every chase woke the orch, though most of them are quick operational fixes: a dead driver to bring back, an idle agent to nudge, a run to resume or hold.
The dobby now starts a piecer for each such stop, a cheap cold agent that settles it with a bounded set of verbs or hands it on to the orch.
The orch's autonomy role file now seats every call at `full` by role.

## The piecer

- **What it takes.** Each run notice (dead driver, usage limit, API-error stall, quiet child) and each chase of an operational stall of a run's child: a driver dead past its respawn cap, an arbiter or unsettled-halt stall, idle agents, a gate or verify past its bound, a row past its time.
  A halt handed to the orch, an agent's open question and a batten run's own stop are chased to the orch as before, so the piecer never takes a stop the arbiter or the tackler could not settle, nor a content call.
- **One per stop.** Each stop gets its own piecer, kept in the dobby's state record (`State.Piecers`), so stops settle in parallel and a re-exec settles a piecer in flight.
- **Its verbs.** Six new settlement-table rows in `internal/stopclass`: `piecer-start`, and one per verb (`piecer-resume`, `piecer-respawn`, `piecer-nudge`, `piecer-goto`, `piecer-hold`).
  Each answers `lym` at `full` and `none` at `off` and `halts`.
  The dobby asks `piecer-start` before it starts one, and the prompt lists only the verbs whose row answers `lym` at the run's level.
  The verbs are `lym loom resume`, `lym loom start` or `lym tender revive`, `lym creel post`, `lym loom goto` and `lym tender pause --hold`.
- **Its verdict.** The piecer writes `verdict.yaml`: `settled` with the last verb it ran (or `none`) and its why, or `escalate` with a question for the orch.
  A settled stop records a `settle` hub event with actor `piecer` and class `lym-settle`.
  The event is batched when the dobby's `beam.orch_wake_batched` lists `lym-settle`, and is otherwise posted at once as a `[dobby piecer]` line.
- **Hand-on.** An escalate, a verdict that does not read (an unknown verdict, a missing why or question, a verb the table did not open) and a piecer past its deadline send the stop's own line on to the orch, ending with the piecer's reason.
  The run-notice or chase event is then recorded as a wake.
  The deadline moves out by the piecer's waits at a usage limit.
- **Stale stops.** Before a piecer starts, and again before its stop goes on, the dobby re-reads the run's child.
  It drops the stop when the child no longer stands at the state, row, history length and repeats it stood at.
- **Severe posts.** No severe post goes for a chased stall while its piecer works.
  After a hand-on, the stall's chase time is reset, so its severe post comes one `beam.halt_chase_min` after the orch got the line.
- **Model.** The worktree-wide `beam.piecer` (`haiku` by default) and `beam.piecer_timeout_min` (10, at least 1), read from the dobby's own `beam.yaml` at each start.
  Setting `beam.piecer: sonnet` upgrades the next piecer with no restart.
  The stencil `beam-template-piecer` keeps its context small: it names the few things to read and forbids content, scope and design calls.

## Seating of calls

`contracts/orchrole/role-autonomy.md` gains "Who takes each call at full":

| Call | Seat |
|---|---|
| a stopped step inside a run's drive | the tackler (`shed.tackler`) |
| a review decision finding, the extra round at the hard cap, a tackler's hand-back | the arbiter (`shed.arbiter`) |
| a run notice, an operational chase | the piecer (`beam.piecer`) |
| what the arbiter or the tackler could not settle, a stop a piecer hands on, a halt handed to the orch, an agent's question | the orch |
| release order, queue, cross-run conflicts, accounts, severe halt classification, the operator on Slack | the orch |
| triage of a batch of notes | the orch, until a triage agent takes it |

The Chases section says that the chase of an operational stall goes to a piecer first, and that the severe post counts from the hand-on.

## Design decisions

- The piecer runs its verbs itself, as the arbiter runs its circling verbs, and the Go side bounds them by listing only the verbs whose row answers `lym`.
  The alternative, the dobby running each verb from a verdict, would need resume, start, goto and hold wired into the dobby.
- The tackler and the piecer stay two roles, as asked: the piecer has its own agent role (`agents.skills.piecer`, empty like the tackler's), its own stencil and its own model key.
  They share the cold-agent spawn path (a shuttle spec with an output file and a timeout) and the form of the model key: one model-spec string.
- "Haiku under 100k context" has no model-spec parameter to pin it.
  The default is the `haiku` alias, and the stencil keeps the reading to the stop's own line, `lym loom status` and the files the line names.
- The batchable classes are unchanged: a piecer's escalation always wakes the orch, since it asks for judgement.
- The describer agent's wiring (`beamDescribeDeps`, `beamDescribeFacts`, `describeGate`) moved from `internal/beamcli/dobbydeps.go` to the new `internal/beamcli/dobbyagents.go` beside the piecer's.
  This keeps the ratcheted file shrinking (1565 to 1497 lines).

## To check by hand

- No live full-autonomy run has driven a piecer; the dobby paths are covered by `TestPiecer_RunNotice` and `TestPiecer_ChaseOfAnUnsettledHalt` over fakes.
- The stencil's commands (`env -C <pair> lym loom resume --why`, `lym loom goto --to <row> --why`, `lym tender pause <slug> --hold`) should be confirmed against an unattended session's shell guard and the verbs' flags.
- A beam dobby whose worktree goes away does not stop its piecers in flight; they end at their own timeout.
- A dead driver at `full` gives two piecers over time: one for the driver-dead run notice and, if the driver is still dead past its cap at the chase, one for the driver chase.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
