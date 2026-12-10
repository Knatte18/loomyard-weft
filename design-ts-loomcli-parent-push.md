# loomcli parent push flows split in parallel, owed-tip and failed-push rules to runpusher, hub-tested rules to loomcore

`ts-loomcli-parent-push` · Task · enhancement, loom, docs · starting · Worktree-Create

Decision record: [Sketch](decision-ts-loomcli-parent-push.md)

Depends on: [`ts-loomcli-queue-flows`](design-ts-loomcli-queue-flows.md)

Filed from the Sketch `ts-loomcli-collapse`.

Takes: TestParentPush_FlowOverOneHub (parentpush_integration_test.go:326-741, thirteen serial steps and a table loop over one parentFixture) and TestLocalLanding_FlowOverOneHub (landlocally_integration_test.go:120-517) over newRunsFixture's four-pair runs template; the owed-tip decision in parentAheadByOwed and parentPushState (internal/loomcli/landingparentpush.go:18-58, whose pure core today is fabriccore.OnlyTips) and the record selection in parentFailedPushWayForward (landingparentpush.go:60-87), called from landingdeps.go:198-205; for D6's moves, withRiskBudget in riskbudget.go, the bug-label check over entryLabels at decision.go:1089-1096, darnTreeScope in darnwiring.go:106-142 and documentSubject's path classification in subjects.go:54. Of D1 it builds only what D11 asks of each task: its tier1 call with D1's command, overlap rule and load rule, each flow it writes at most 6 s alone, and its traced git process count; D1's package figures are ts-loomcli-families'. Of D2 it builds the step rule over the two flows, with the fourth critical effect kind, ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin, a named step. Of D6 it builds only the moves to internal/loomcore and the cut of the hub steps whose rules move, in riskbudget_integration_test.go, entrylabels_integration_test.go, darntreescope_integration_test.go and subjects_integration_test.go; every other step and the fold into families are ts-loomcli-families'.
Delivers: TestParentPush_FlowOverOneHub split into parallel flows, each at most 6 s alone, sharing no push backoff, without the steps D5 cuts and with every step D5 names as staying; TestLocalLanding_FlowOverOneHub under D2; pure functions in internal/runpusher for the owed-tip decision and the failed-push record selection with tier0 rows, called by landingparentpush.go; pure functions in internal/loomcore, standard library only, for the recipe's risk budget from config, the per-call classification of entry labels and of darn's tree scope, and the subjects reads' path classification, each with tier0 rows and called by the loomcli code it came from; its git process count and its D10 update.
Exports: runpusher's owed-tip and failed-push record selection functions, called in production by parentPushState and parentFailedPushWayForward in internal/loomcli/landingparentpush.go; loomcore's risk budget, entry label, tree scope and subject path functions, called in production by withRiskBudget (riskbudget.go), the scope-closed refusal in decision.go, darnTreeScope (darnwiring.go) and documentSubject (subjects.go), all in this part.

The part changes these packages:

- internal/loomcli (about 380 changed lines)
- internal/runpusher (about 200 changed lines)
- internal/loomcore (about 440 changed lines)
- docs/research (about 25 changed lines)
