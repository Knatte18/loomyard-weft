# Run machinery runs at every level, and the orch settles a run's stops as one rule

`run-machinery-core` · Task · enhancement, dobby, arbiter, shed, orch, loom, shuttle, stencil, pattern, docs

Decision record: [Sketch](decision-run-machinery-core.md)

Depends on: [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md), [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md), [`tenting-git-policy-missing`](design-tenting-git-policy-missing.md)

Filed from the Sketch `autonomy-full-module`.

Takes: The Sketch's decision record, and main with stall-watch-fixes (bb0b3edff) and piecer-hold-own-run (8c88345d9) landed: this part carries both onto D2, so a stall standing after its second chase is posted as a knock-off at every level. Where the code differs from the record's file names: persistFailed is in internal/shedengine/persist.go, knockOffHaltLine in internal/dobbyengine/chaseline.go and runNoticeErrorMax in internal/dobbyengine/runnotice.go. The two Bouncer predicates that read the rows are SpentBudgetEscalates and HardCapOperatorAlone in internal/shedrecipe, wired at internal/loomcli/wiring.go:941. tenting-git-policy-missing adds a refusal of a tented start while the hub's host git policy is not approved; that refusal needs the operator's approval too, so it takes the RefusalOperatorApproval mark as well.
Delivers: D2 but its settings bullets: the rows of the arbiter, landing-rerun, the stall chain, knock-off, the relay's steps (autonomy-route, answerer-start, held-round-hold), beam-drained and file-recurring go, each mechanism runs at every level, and stopclass.Settle takes no level. The rows orch-wake, discussion, raddle-proposal and drift-judge, whose verdict is a setting, stay for autonomy-two-levels. D9 whole. D3's run-stop rows and every accept-held branch go, held leaves the verdict set, and orch-role.md states the one rule. The removed rows join removedAutonomyRows, so a cell a hub still holds on one is skipped and blocks no config write until autonomy-two-levels drops it and names it in its notice. D3's halt classing: RefusalOperatorApproval, its mark in refusedStart, the Refusal field and envelope key, and the operator-step class handed back ahead of the tackler, with the classOf and checkStart test rows; and the knock-off of such a halt carries its way forward whole, with the hold-lift and resume commands. The level off still exists after this part, and today's internal/autonomyengine runs the relay's steps at every level under its present name. The user note, and the command that closes it, are run-relay-split's. The part corrects the docs, stencils and pattern text that name a row it removes.
Exports: shedengine.RefusalOperatorApproval, set by internal/shuttleengine and read by internal/sheddriver in this part; the Stop.Refusal field and the refusal key of the step's error envelope, written by internal/shedverbs and read by internal/sheddriver in this part; stopclass.Settle without a level, called by internal/sheddriver and internal/hubview in this part.

The part changes these packages:

- internal/stopclass (about 150 changed lines)
- internal/arbiterstop (about 120 changed lines)
- internal/shedarbiter (about 60 changed lines)
- internal/shedrecipe (about 20 changed lines)
- internal/shedadapters (about 20 changed lines)
- internal/testkit/envkit (about 5 changed lines)
- internal/loomcli (about 110 changed lines)
- internal/sheddriver (about 170 changed lines)
- internal/shedverbs (about 40 changed lines)
- internal/shedengine (about 10 changed lines)
- internal/shuttleengine (about 30 changed lines)
- internal/dobbyengine (about 430 changed lines)
- internal/autonomyengine (about 120 changed lines)
- internal/orchroute (about 15 changed lines)
- internal/hubview (about 10 changed lines)
- internal/beamcli (about 20 changed lines)
- contracts/orchrole (about 45 changed lines)
- contracts/stencils (about 75 changed lines)
- pattern (about 15 changed lines)
- docs (about 35 changed lines)
