# Card 17 — planparser-deletion

**Edit:**
- `internal/planparser#`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Delete `internal/planparser`'s narrow tests that a kept row or flow covers, from the redundancy report's candidate list, and the tests that re-check quarry's or `plankit`'s registries (D5, and the record's added entries on report-driven deletion).

The evidence is this one command, run from the worktree root after the package's other cards:
`go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/planparser -out .scratch/test-redundancy-test-cut-loom-plan.md`,
after `rm -f .scratch/test-redundancy-test-cut-loom-plan.md`, since a run whose tags differ from the file's header refuses.
The file is not committed.
Its stderr line `redundancy: ./internal/planparser (<n> tests)` and the report's candidate list are the evidence, never a verdict (D5, `PATTERN-test-speed`).

A listed candidate is deleted only after a hand check that a kept row or flow asserts what it asserts;
candidates are deleted together only when they are all in the report's removable set;
a candidate whose assertions differ is kept, or folded as a row into the test that holds its behaviour.
`TestShippedGlyphAlphabets_AreOnesQuarryParses` goes whatever the report says: it checks that quarry parses every shipped alphabet, quarry's own answer.
Kept under their names: `TestValidate_GoldenFixture_ZeroFindings`, `TestParsePlan_GoldenFixture`, `TestValidate_Findings`, `TestPlanRewrites`, and `shape_enforcement_test.go`'s guards, whose seeded self-tests may fold into one table (D5);
`shape_test.go`'s `TestRefKindEnumMatchesAllRefKinds` and `TestLedgerCompleteness` stay, since `internal/planparser/shape.go` names them,
and so does `TestRefGateConstantsMatchLedger`, the sync check `pattern/PATTERN-sole-parsers.md` lists among the enforcing checks.
`export_test.go`'s `ParsePlanIn` goes if nothing calls it after the cut (D5).
A removed name that other text names has the text updated in the same commit, found by `grep -rn` over the tree outside dated reports (D8).
Each deleted test gets its ledger line in the `planparser` section.
The card removes tests and adds none; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Removes planparser tests the report and a hand check show redundant plus one quarry-registry check; production code and other packages are untouched.
