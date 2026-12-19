# Card 34 — shedadapters-decision-rules

**Create:**
- `internal/shedadapters/bouncerdecisionrules.go`
- `plan:internal/shedadapters#decisionRouteFacts` -> `type decisionRouteFacts struct`
- `plan:internal/shedadapters#decisionRouteStep` -> `type decisionRouteStep int`
- `plan:internal/shedadapters#decideDecisionRoute` -> `func decideDecisionRoute(facts decisionRouteFacts) decisionRouteStep`
- `plan:internal/shedadapters#decisionAcceptFacts` -> `type decisionAcceptFacts struct`
- `plan:internal/shedadapters#decisionAcceptStep` -> `type decisionAcceptStep int`
- `plan:internal/shedadapters#decideDecisionAccept` -> `func decideDecisionAccept(facts decisionAcceptFacts) decisionAcceptStep`
- `plan:internal/shedadapters#decisionContinueFacts` -> `type decisionContinueFacts struct`
- `plan:internal/shedadapters#decisionContinueStep` -> `type decisionContinueStep int`
- `plan:internal/shedadapters#decideDecisionContinue` -> `func decideDecisionContinue(facts decisionContinueFacts) decisionContinueStep`
- `plan:internal/shedadapters#TestDecideDecisionRoute` -> `func TestDecideDecisionRoute(t *testing.T)`
- `plan:internal/shedadapters#TestDecideDecisionAccept` -> `func TestDecideDecisionAccept(t *testing.T)`
- `plan:internal/shedadapters#TestDecideDecisionContinue` -> `func TestDecideDecisionContinue(t *testing.T)`

**Edit:**
- `internal/shedadapters#Bouncer.routeDecisions`
- `internal/shedadapters#Bouncer.settleDecisionAccept`
- `internal/shedadapters#Bouncer.settleDecisionContinue`

**Uses:**
- `internal/shedadapters/doc.go`

**After:**
- `33-shedadapters-cap-rules`

**Intent:** Move the Bouncer's decision-finding routing into staged pure functions (D2), in `internal/shedadapters/bouncerdecisionrules.go` (new), staged as card 33's functions are; neither makes a gate, verify-tree, git or file call.

`decideDecisionRoute`, for `routeDecisions`: with decision escalation off, pass; read the parent findings, and pass on a failed read or none;
read the escalation record, and pass on a failed read or a record of another cause;
read the decision file, degrading on a failed read only when the record exists and passing otherwise;
pass on a decision of another cause or a settled accept; escalate an undecided round; settle a recorded continue; settle a recorded accept.

`decideDecisionAccept`, for `settleDecisionAccept`: the caller computes the refusal first, as now;
an admitted accept over a CONTINUE or CIRCLING verdict with open BLOCKING keys of another class holds; an admitted accept passes;
a refused accept reads `budgetReached` and re-judges below the budget; at the budget it reads `atHardCap`, retiring and escalating again below the hard cap, and archiving the judge outputs and halting at or past it.
`decideDecisionContinue`, for `settleDecisionContinue`: the caller computes the refusal first, as now;
a refused continue is re-judged; otherwise it reads `atHardCap`, retiring and escalating with cause decision at or past the hard cap,
and below it ensures the next round's focus and returns the Stuck whose `BudgetExempt` reads `budgetReached`.

The three tests are `tier0` tables, `t.Parallel`, about 0.1 seconds each in one `tier0` run; each row builds its fact struct and asserts the step, one row per step.

**ImpactSummary:** Three Bouncer methods in `internal/shedadapters/bouncerdecision.go` call new pure functions between unchanged reads; decisions, records and seam order are unchanged.
