# dobbyengine: a cold piecer settles run notices and chases at full

At `full` autonomy the dobby no longer wakes the orch for a run notice or for the chase of an operational stall;
a halt handed to the orch, an agent's question and a stop at a run's own batten row still do.
It starts one cold agent, the piecer, per stop, so stops settle in parallel and none waits on a shared agent.
The piecer is the dobby's counterpart to the shed's tackler: the tackler repairs a run's own stopped steps inside the drive, the piecer settles stops from outside it.
The orch's role text now seats every call at `full` by role.

## What changes

- `internal/dobbyengine/piecer.go` adds the piecer.
  - It takes each run notice (dead driver, usage limit, API-error stall, quiet child).
  - It takes the chase of a driver, arbiter, unsettled, idle, gate, verify or overrun stall.
  - A halt handed to the orch, an agent's open question, and a stop at a run's own batten row stay with the orch.
- Each piecer writes one verdict file: `settled` with the last verb it ran and its why, or `escalate` with a question.
  - A settled stop records a `lym-settle` hub event with `piecer` as actor and the why, batched as `beam.orch_wake_batched` decides.
  - An escalate, an unreadable verdict, or a piecer past its deadline sends the stop's own line to the orch, ending with the piecer's reason.
- Before a piecer starts, and again before its stop goes on to the orch, the dobby drops a stop whose run's child has moved on from where it stood.
- Piecers in flight are kept in the dobby's state record, so a restarted dobby settles them.
- The piecer's verbs are resume, respawn (`lym loom start` or `lym tender revive`), a creel nudge, `lym loom goto` and `lym tender pause --hold`.
  Each asks its own row of the settlement table in `internal/stopclass`: a new `ActionPiecerStart` and one action per verb, all `lym` at `full` and none below.
  The prompt lists only the verbs whose row gives them to lym at the run's level.
- `beam.piecer` is the piecer's model-spec, read at each start, so a change from `haiku` to `sonnet` takes effect on the next stop with no code change.
  The default is `haiku`; the 100k context bound the scope asks for is not built (see Check by hand).
  `beam.piecer_timeout_min` (default 10, floor 1) bounds one piecer's run.
  Both are worktree-wide keys, left out of a run's settings and out of the landing's config-change notice.
- A new stencil, `contracts/stencils/beam/beam-template-piecer.md`, opens the piecer, and `agentconfig` gains the `piecer` role.
- `contracts/orchrole/role-autonomy.md` gains "Who takes each call at full", a table seating the tackler, the arbiter, the piecer and the orch's own calls.
  Note triage stays with the orch on the `[dobby triage]` line until a triage agent takes it.
- `docs/overview.md` and the settlement table text describe the piecer.
- The description-rewrite deps in `internal/beamcli` move from `dobbydeps.go` to the new `dobbyagents.go`, which also wires the piecer's seams.
  The move changes no behaviour.

## Design decisions

- The piecer is a separate role from the tackler.
  The two share the cold-agent spawn path and the form of the model key, but not the seat.
- Any failure to start a piecer, or a missing seam, reports the stop as not taken, so it goes to the orch as before.
- While a piecer works on a chased stall, no severe post goes.
  The severe-post interval counts from the hand-on.
- The piecer takes no call on a run's content or design, and no stop the arbiter or the tackler could not settle.

## Check by hand

- The change is covered by unit tests in `piecer_test.go` and `stopclass_test.go`, and has no end-to-end check.
  Start a run at `full`, stop its driver, and check that a piecer settles it and that the `lym-settle` event names `piecer`.
- `internal/dobbyengine/piecer.go`: a halt handed to the orch and an agent's question are listed as never chased to a piecer.
  Check that no chase path reaches a piecer for either.
- The piecer's 100k context bound is not built:
  `beam.piecer` resolves to the `haiku` alias, `internal/modelspec` has no context parameter,
  and only the stencil's advice to read a few files stands in for the cap.
  Decide whether that is enough or the bound needs its own change.
- `internal/dobbyengine/piecer.go`, owed-line attempts: `piecerPostAttempts` counts probe ticks, and a tick that comes faster than expected could exhaust the three attempts early.
  Check that the bound holds at the dobby's fastest tick.
- `internal/dobbyengine/piecer.go`, halt and question chases: they are kept from the piecer only by the `piecerStallKinds` list.
  Check that a new stall kind cannot reach a piecer by default.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine

A run below `full` is untouched, since each new settlement-table row is `none` there.
At `full`, a wrong piecer verdict could resume, restart, nudge, rewind or hold a run without the orch waking.
The verbs are bounded by the table rows, and every call is recorded as a `lym-settle` event the orch reads and may override.
