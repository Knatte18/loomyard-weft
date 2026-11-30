# The dobby starts a jacquard task ahead of a dependency whose plan is approved, one parked run per chain

`plan-ahead-start` · Task · feature, dobby, shed, batten · draft

Decision record: [Sketch](decision-plan-ahead-start.md)

Depends on: [`dependency-await-realign`](design-dependency-await-realign.md), [`dobby-parked-runs`](design-dobby-parked-runs.md)

Filed from the Sketch `pipelined-chain-planning`.

Takes: Every earlier part: the rows end to end, the parked state, the dobby's parked-run handling and the board's ahead_of. It builds D1 and D8 whole, and of D6 the bound on plan-ahead starts: no plan-ahead start while the dobby's counted runs, those whose entry carries ahead_of or whose Pending lists a dependency, number beam.max_runs or more, each admitted start counting before the next is weighed. It carries D6's tier1 criterion as the part that turns plan-ahead on end to end, writing the tier1 tests the earlier parts' code does not already pin.
Delivers: The plan-ahead readiness check in the dobby's start pass beside the pending check, telling the case by the recipe's rows, a Dependency-Await row and a run needing no Discussion, never the recipe's name; the counts-as-planned rule reading the dependency's recipe through block rows and following on_done from the on_done of the row carrying approve_seam: plan, never an on_stuck ring, refusing an entry with ahead_of; beam.plan_ahead, default true, through dobbyengine's per-task beam lookup (internal/dobbyengine/tasksetting.go); the dobby view's waiting list and heldStart's refusal branch reading the same condition; boardengine.Dependencies.Pending unchanged; the tests the criteria name.
Exports: beam.plan_ahead and the dobby's plan-ahead start.

The part changes these packages:

- internal/dobbyengine (about 450 changed lines)
- internal/beamcli (about 80 changed lines)
- internal/shedbuild (about 100 changed lines)
- internal/battencli (about 250 changed lines)
