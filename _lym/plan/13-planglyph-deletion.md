# Card 13 — planglyph-deletion

**Edit:**
- `internal/planglyph#`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Delete `internal/planglyph`'s narrow `tier0` tests that a kept row or flow covers, from the redundancy report's candidate list (D5, and the record's added entries on report-driven deletion).

The evidence is this one command, run from the worktree root after the package's other cards:
`go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/planglyph -out .scratch/test-redundancy-test-cut-loom-plan.md`,
after `rm -f .scratch/test-redundancy-test-cut-loom-plan.md`, since an earlier run's header may hold other tags and a run whose tags differ refuses.
The file is not committed.
Its stderr line `redundancy: ./internal/planglyph (<n> tests)` and the report's candidate list are the evidence, never a verdict (D5, `PATTERN-test-speed`).

A listed candidate is deleted only after a hand check that a kept row or flow asserts what it asserts;
candidates are deleted together only when they are all in the report's removable set;
a candidate whose assertions differ is kept, or folded as a row into the test that holds its behaviour.
Kept under their names: the two `tier1` tests, `TestGitQueryError`, the guards of `chokepoint_enforcement_test.go` and `status_enforcement_test.go`, whose seeded self-tests may fold into one table per guard (D5),
and `alphabetscan_enforcement_test.go`'s scan, which `pattern/PATTERN-language-table.md` names as the alphabet rule's enforcement.
The rig's remaining duplicate helpers fold (D3): `writePlanFixture` into `writeLanguagePlan`, and `writeFixtureFiles` into `applyEdits`, every caller moving to the kept helper in the same commit.
The per-language chain tests may become rows of one table over `copyChainFixture`'s fixtures where they assert the same steps.
A `testdata/glyphchain` subdirectory, or a `testdata/*chain` module, that no kept test reads goes (D5).
A removed name that other text names has the text updated in the same commit, found by `grep -rn` over the tree outside dated reports (D8);
the `docs/research/no-fake-other-modules/webster-shed.md` rows naming `planfixture_helper_test.go`, `planglyph_test.go`, `handle_test.go`, `drift_test.go` or `index_test.go` name the replacement when the named file goes, their verdicts kept.
Every helper nothing reads after the deletion goes.
Each deleted test gets its ledger line in the `planglyph` section.
The card removes tests and adds none; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Removes planglyph tests the report and a hand check show redundant; production code and other packages are untouched.
