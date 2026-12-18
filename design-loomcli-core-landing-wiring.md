# loomcli tests on shared hub templates; queue, parent push, reads and wiring rules into loomcore

`loomcli-core-landing-wiring` · Task · enhancement, loom, landing

Decision record: [Sketch](decision-loomcli-core-landing-wiring.md)

Depends on: [`autonomy-two-levels`](design-autonomy-two-levels.md), [`run-machinery-core`](design-run-machinery-core.md)

Filed from the Sketch `loomcli-test-restructure`.

Takes: run-machinery-core and autonomy-two-levels landed, with their changes to wiring.go, pawlwiring.go, wiringfamily_autonomy_test.go and wiringfamily_pairhub_test.go. This part builds the record's tasks A, B, C and D of D1 in that order, as one run: the criteria's 'A's, B's, C's and D's change description' all mean this part's change description, which states every figure each of those criteria asks for. D1 clauses built here: A first; each new internal/landingshed or internal/runpusher row in a new test file of this part's own; B and C leave landingdeps.go to the D step; export_test.go and builderbudget_test.go change only under D2 here and under D10 in loomcli-core-records-await. D10 clauses built here: the landing lowers the baselines its change beats (tier1 has none yet, so this landing sets it), states no lym gate baseline raise for internal/loomcli, and a family over its bar drops further steps of its own family. The cleanup of D2 waits on a timer inside a select; today waitForFixtureProcessesToExit (smoke_helpers_test.go:428-471) waits in time.Sleep, so this part changes that wait.
Delivers: D2 whole: one registered template per hub shape, one copy helper that every hubforge.Copy* call of the package's test files goes through, tier2 files included, with waitForFixtureProcessesToExit registered on each copy. D3 whole: the queue family keeps four flows, with tier0 rows in a new internal/landingshed test file for any rule a dropped subtest alone asserted. D4 whole: parent push keeps two flows and local landing its real-merge steps, with tier0 rows in a new internal/runpusher and a new internal/landingshed test file first. D5 whole: the rules of wiring.go, landingdeps.go, aheadwiring.go and pawlwiring.go move into new internal/loomcore files with tier0 rows, aheadCheckGotoGuard and codeBranchHoldsOwnCommit stay, the readsfamily_*, wiringfamily_* and wiring_* tests keep one step per seam kind, and the ratchet entries of wiring.go and landingdeps.go in cmd/lym/filelength_test.go drop to the new lengths. D8 and D9 hold for every test this part keeps or cuts.
Exports: The copy helper in internal/loomcli's test files, called by every family's fixtures in this part and in loomcli-core-records-await. The new internal/loomcore functions of D5, each called from the wiring.go, landingdeps.go, aheadwiring.go or pawlwiring.go code it leaves, in this part. No production symbol is added to internal/landingshed or internal/runpusher: their new rows test rules already there.

The part changes these packages:

- internal/loomcli (about 460 changed lines)
- internal/loomcore (about 800 changed lines)
- internal/landingshed (about 130 changed lines)
- internal/runpusher (about 50 changed lines)
- cmd/lym (about 5 changed lines)
