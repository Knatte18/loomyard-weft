# Ahead-Await and the DependencyAwait engine: park on a pending dependency, then merge the parent and set the aligned tip

`ahead-await-merge` · Task · feature, loom, shed, landing, drift, batten, report · starting · Worktree-Create

Decision record: [Sketch](decision-ahead-await-merge.md)

Depends on: [`plan-ahead-check`](design-plan-ahead-check.md)

Filed from the Sketch `pipelined-chain-planning`.

Takes: plan-ahead-check's record, parser, snapshots, ahead_of setter and row names. Of D2 it builds: the park at Ahead-Await on a wait verdict; the refusal of a goto to Ahead-Check once B's code branch holds a commit of its own, with the way forward of a goto to Plan-Write or a later row; and the first requirement of the round-3 Added after Discussion entry, that a run yielding on an unapproved snapshot is re-called until snapshot_wait_min passes even after Run-Shed has respawned its driverless running child respawnCap times with no status write between (internal/battenshed/innerrun.go), with a test reaching the wait verdict past that count. Of D3 it builds every bullet. Because D3 merges as D5's step 3 does and relies on D5 step 4's branch point, it builds of D5: the DependencyAwait engine; the Dependency-Await row between Plan-Bouncer's Done and Drift-Await, registered in the shedrecipe map with on_reroute: Plan-Burler-Review in contracts/recipes/jacquard-recipe.yaml; step 1; step 2's park; step 3 whole, its park-mark clear committed alone first, the catch-up from origin through fabric, parentMergeTip with takeOwedLocal off, the ancestor check and its three Stuck kinds with their ways forward, Parent-Align's merge step alone from internal/landingshed, the merge record and the merged tip mark; and of step 4 only the branch-point rule, the merge record's merged tip when a merge record exists, otherwise the merge base with the local parent, in pairMergeBase (internal/loomcli/darnwiring.go) and gitFacts (internal/driftcli/wiring.go, reading landingshed.ReadMergeRecord). Of D6 it builds the park mark's first bullet, written and committed before a DependencyAwait row yields on a pending dependency unless the committed HEAD already holds it, and the clears at D3's merge and D5 step 3. Until dependency-await-realign lands, Dependency-Await after step 3 marks the record merged and settled, sets the aligned tip and is Done.
Delivers: The Ahead-Await and Dependency-Await rows on the DependencyAwait engine, each deciding its off in its own call; Plan-Bouncer's on_done set to Dependency-Await; the merge step exported from internal/landingshed for a caller outside Parent-Align; the shared branch-point rule in both readers; the tier1 tests the two criteria name, the merge's three Stuck rows driven at Ahead-Await included.
Exports: The DependencyAwait engine with its park, merge and mark-writing steps as seams dependency-await-realign extends with steps 4 to 8; the park mark in the plan-ahead record, read from the records checkout's committed HEAD; the exported Parent-Align merge step.

The part changes these packages:

- internal/loomshed (about 750 changed lines)
- internal/landingshed (about 150 changed lines)
- internal/loomcli (about 150 changed lines)
- internal/driftcli (about 50 changed lines)
- internal/shedrecipe (about 50 changed lines)
- contracts/recipes (about 25 changed lines)
- internal/battenshed (about 60 changed lines)
- internal/reportengine (about 5 changed lines)
