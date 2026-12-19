# Card 26 — loomengine-deletion

**Edit:**
- `internal/loomengine#`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Delete `internal/loomengine`'s narrow tests that a kept row or flow covers, from the redundancy report's candidate list (D5, and the record's added entries on report-driven deletion).

The evidence is this one command, run from the worktree root after the package's other cards:
`go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/loomengine -out .scratch/test-redundancy-test-cut-loom-plan.md`,
after `rm -f .scratch/test-redundancy-test-cut-loom-plan.md`, since a run whose tags differ from the file's header refuses.
The file is not committed.
Its stderr line `redundancy: ./internal/loomengine (<n> tests)` and the report's candidate list are the evidence, never a verdict (D5, `PATTERN-test-speed`).

A listed candidate is deleted only after a hand check that a kept row or flow asserts what it asserts;
candidates are deleted together only when they are all in the report's removable set;
a candidate whose assertions differ is kept, or folded as a row into the test that holds its behaviour.
A test that pins a stencil's static wording goes whatever the report says, such as `TestPriorPlanBlock_RendersHeadingArchiveAndBullets`'s check of the "Prior plan" heading; its checks of what Go fills stay (D5).
Kept under their names: the four tables of the config card, `TestSeatTables`, `TestArbiterRecords`, `TestArbiterJSONRecords` and `TestConfigTemplate_ContainsEveryConfigYAMLTag`.
`anomaly_test.go` stays, since `internal/loomengine/anomaly.go` names it, with the tests it holds unless the text follows (D8).
A removed name that other text names has the text updated in the same commit, found by `grep -rn` over the tree outside dated reports (D8).
Every helper nothing reads after the deletion goes (D5).
Each deleted test gets its ledger line in the `loomengine` section.
The card removes tests and adds none; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Removes loomengine tests the report and a hand check show redundant; production code and other packages are untouched.
