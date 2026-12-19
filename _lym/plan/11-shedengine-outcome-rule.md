# Card 11 — shedengine-outcome-rule

**Create:**
- `internal/shedengine/steprules.go`
- `plan:internal/shedengine#outcomeFacts` -> `type outcomeFacts struct`
- `plan:internal/shedengine#outcomeArm` -> `type outcomeArm int`
- `plan:internal/shedengine#decideOutcome` -> `func decideOutcome(facts outcomeFacts) outcomeArm`
- `plan:internal/shedengine#TestDecideOutcome` -> `func TestDecideOutcome(t *testing.T)`

**Edit:**
- `internal/shedengine#Shed.stepLocked`
- `internal/shedengine#Shed.rerouteStuck` -> `func (s *Shed) rerouteStuck(st Status, def ProducerDef, output OutputPointer, startedAt string, arm outcomeArm) (StepResult, error)`

**Uses:**
- `internal/shedengine/doc.go`
- `internal/shedengine#episodeStuckCount`
- `internal/shedengine#effectiveMaxBounces`
- `internal/shedengine#rerouteCount`

**Intent:** Move the choice of the next row and state for a producer's outcome into a pure function (D2): on-done, on-stuck, the budget boundary, awaiting, exempt and the reroute cap.

`internal/shedengine/steprules.go` (new) declares `outcomeFacts`, `outcomeArm` with its named constants, and `decideOutcome`.
`outcomeFacts` carries what `stepLocked` holds once the producer call returns: whether the call failed and whether the context was cancelled then,
the outcome, the pointer's `Reroute`, `Halt`, `BudgetExempt` and `GenerationStart` marks, the row's `OnStuck`, `OnDone` and `OnReroute`,
the episode's Stuck count from `episodeStuckCount` over the history read at step 1 and the budget from `effectiveMaxBounces`, and the row's reroute count from `rerouteCount`.
`decideOutcome` returns one arm: a cancelled pause, a failed call, a reroute with no `OnReroute`, a reroute, a capped reroute, a halt at the row,
a budget halt, a routed Stuck, an awaiting halt, a terminal Done, a routed Done, a yield, or an unrecognised outcome.
The order of its branches is the order of today's `switch` in `stepLocked` and of `rerouteStuck`'s checks: a halt wins over `OnStuck`, an exempt or generation-start Stuck skips the budget comparison, and the reroute cap is `rerouteCap`.
It makes no file call.

`stepLocked` fills the facts after `def.Producer.Call` returns, with no read in between, and runs each arm's effects as it does today:
the context's `Err` is read only when the call failed, as now;
`routedState`'s fresh read stays inside the routed arms, after the decision, as now; every persist keeps its arguments.
`rerouteStuck` takes the arm as a new last parameter and runs the matching reroute effects, with no decision of its own; its one caller is `stepLocked`.
Its doc comment and the file comment of `internal/shedengine/reroute.go`, which say it decides the cap and the missing `OnReroute`, are rewritten to say it carries out the arm `decideOutcome` chose.

`TestDecideOutcome` is a `tier0` table, `t.Parallel`, adding about 0.1 seconds to one `tier0` run.
Each row builds `outcomeFacts` and asserts the arm: one row per arm, the budget boundary at the budget and one below,
an exempt and a generation-start Stuck at the budget, a halt over a row with `OnStuck`, and the reroute count at the cap and one below.

**ImpactSummary:** Two methods of `Shed` call a new pure function; the status writes, their order and every exported result are unchanged; no other package is touched.
