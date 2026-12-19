# Card 32 — burlerengine-deletion

**Edit:**
- `internal/burlerengine#`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Delete `internal/burlerengine`'s narrow tests that a kept row or flow covers, from the redundancy report's candidate list (D5, and the record's added entries on report-driven deletion).

The evidence is this one command, run from the worktree root after the package's other cards:
`go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/burlerengine -out .scratch/test-redundancy-test-cut-loom-plan.md`,
after `rm -f .scratch/test-redundancy-test-cut-loom-plan.md`, since a run whose tags differ from the file's header refuses.
`tier3` stays out of the tags, so the four smoke tests are left as they are.
The file is not committed.
Its stderr line `redundancy: ./internal/burlerengine (<n> tests)` and the report's candidate list are the evidence, never a verdict (D5, `PATTERN-test-speed`).

A listed candidate is deleted only after a hand check that a kept row or flow asserts what it asserts;
candidates are deleted together only when they are all in the report's removable set;
a candidate whose assertions differ is kept, or folded as a row into the test that holds its behaviour.
Kept under their names: `TestConcludeHalf`, `TestEngine_ReviewFixAndResume`, `TestComposePrompt_FillsAndFragments`, `TestParentAskAndAssistRecordMoves`, `TestParentAsks_KeptCopiesAcrossProcesses` and the `tier3` smoke tests.
`export_test.go`'s `KeepAssistReports` goes only if nothing calls it after the cut (D5).
A removed name that other text names has the text updated in the same commit, found by `grep -rn` over the tree outside dated reports (D8).
Every helper nothing reads after the deletion goes (D5).
Each deleted test gets its ledger line in the `burlerengine` section.
The card removes tests and adds none; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Removes burlerengine tests the report and a hand check show redundant; production code and other packages are untouched.
