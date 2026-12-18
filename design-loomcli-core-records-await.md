# loomcli records, history, await and pusher rules into loomcore; package target, builder cap and PATTERN-loom-core

`loomcli-core-records-await` · Task · enhancement, loom, pattern

Decision record: [Sketch](decision-loomcli-core-records-await.md)

Depends on: [`loomcli-core-landing-wiring`](design-loomcli-core-landing-wiring.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`run-machinery-core`](design-run-machinery-core.md)

Filed from the Sketch `loomcli-test-restructure`.

Takes: loomcli-core-landing-wiring landed: the copy helper and shared hub shapes of D2, the D5 rules in internal/loomcore and the lowered ratchet entries of wiring.go and landingdeps.go in cmd/lym/filelength_test.go. This part builds the record's tasks E, F and G of D1 in that order, as one run: the criteria's 'E's, F's and G's change description' all mean this part's change description, which states every figure each of those criteria asks for. D1 clauses built here: E's ratchet entry of decision.go lowered after D's; export_test.go and builderbudget_test.go change only under D10. The approve and seed row tables D6 names have no table of that name in the code; the nearest candidates are resolveSeedDriver, resolveSeedRecipe, loomSeedFor and bootstrapCommitPaths in sharedbootstrap.go, seedRecipe and planApprovedReader in decision.go, and approveDiscussion and seedDiscussedRecord in discussionrecord.go, which this part reads first and moves where they decide over read values.
Delivers: D6 whole: the decisionWay* choice of decision.go, the record-replace trailer reading of projectrecord.go with recordhistory_test.go's tier0 rows, and the approve and seed rules move into new internal/loomcore files; ruling.go, driftwiring.go and decisionreplace_test.go change for their use alone; the recordsfamily_* and historyfamily_* tests, arrasrecord_integration_test.go, bootstrapheal_integration_test.go, stencilpins_integration_test.go and sharedbootstrap_test.go keep the steps needing a real commit, rename detection or a merge base; decision.go's ratchet entry drops. D7 whole: the strand and park choices of resume.go, gotoresume.go, start.go and parkwait.go and the pause and skip verdicts of pusher.go and prepush.go move into new internal/loomcore files; the await and pusher tests keep the real-merge and real-push steps; the four tier2 tests' steps stay. D10 whole: further cuts while the package is over D10's tier1 figures, the unused export_test.go exports removed, and builderCallCap set to the scan's count. D11 whole: PATTERN-loom-core in PATTERN.md with its background file pattern/PATTERN-loom-core.md. D8 and D9 hold for every test this part keeps or cuts.
Exports: The new internal/loomcore functions of D6 and D7, each called from the decision.go, projectrecord.go, sharedbootstrap.go, resume.go, gotoresume.go, start.go, parkwait.go, pusher.go or prepush.go code it leaves, in this part.

The part changes these packages:

- internal/loomcli (about 330 changed lines)
- internal/loomcore (about 1260 changed lines)
- cmd/lym (about 5 changed lines)
- pattern (about 40 changed lines)
- . (about 3 changed lines)
