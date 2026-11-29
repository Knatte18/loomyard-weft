# Dependency-Await re-captures drift, runs the gate and the ahead-align fixer, records within a cap and reroutes to Plan-Review

`dependency-await-realign` · Task · feature, loom, landing, drift, stencil · draft

Decision record: [Sketch](decision-dependency-await-realign.md)

Depends on: [`plan-ahead-plan-inputs`](design-plan-ahead-plan-inputs.md), [`parked-run-state`](design-parked-run-state.md)

Filed from the Sketch `pipelined-chain-planning`.

Takes: ahead-await-merge's DependencyAwait engine, rows, merge record and branch-point rule; plan-ahead-plan-inputs' exemption switch; parked-run-state's runfsm states and goto clear. Of D5 it builds: step 4 apart from the branch-point rule ahead-await-merge built, that is the re-capture through driftengine's main capture when drift.enabled is on, skipped for a recorded scope of off or deferred, CheckMainCapture admitting a running Dependency-Await and one blocked on a capture halt, deferAdmitted admitting lym drift defer at that halt on CaptureHaltPrefix, the detached child or in-process start as Drift-Baseline's, the wait on the capture lock as Drift-Await's, no second capture while one holds the lock or a passed one exists on the merged tip, and the Stuck under CaptureHaltPrefix with the capture's own refusal and way forward; steps 5 to 8 whole, replacing ahead-await-merge's interim Done after step 3; and the second requirement of the round-3 Added after Discussion entry, that step 8's Stuck on gate findings with no amending entry names the goto to Plan-Burler-Review only once an amending entry is recorded, or not at all, beside the decision-add-then-resume and goto-to-Plan-Write ways forward, since settledSegmentGuard (internal/loomcli/settledguard.go) refuses that goto otherwise. It builds every bullet of D7.
Delivers: The ahead-align landingshed fixer mode beside FixerModeParentAlign, one cold session whose attempts record is keyed on Dependency-Await, reading the merge record, the merged range with each recorded dependency's landing commits, every snapshot, B's record and plan and step 5's findings, and writing a re-align report with one parser that refuses no unknown key; Go's check of the report; the card count against tapestry.plan_ahead.realign_cap, default 8, refusing a value below 1 by key name; recording at or under the cap through lym loom decision add's writer with amends-plan on every entry under the label ahead-align, a constant beside decisionByArbiter in internal/loomcli/decision.go admitted only to the in-process call, its heading reading (ahead-align, <date>); the over-cap Stuck naming the report's path; the realigned, merged and settled marks; the reroute through on_reroute; the ahead-align fixer stencil; the tier1 tests the criteria name, the table of every new Stuck of the rows included.
Exports: The finished Dependency-Await row and the ahead-align fixer mode.

The part changes these packages:

- internal/loomshed (about 650 changed lines)
- internal/landingshed (about 350 changed lines)
- internal/driftengine (about 60 changed lines)
- internal/loomcli (about 200 changed lines)
- internal/loomengine (about 40 changed lines)
- contracts/stencils (about 60 changed lines)
