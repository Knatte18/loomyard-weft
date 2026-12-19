# Card 22 — loomrecipe-deletion

**Edit:**
- `internal/loomrecipe#`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Delete `internal/loomrecipe`'s narrow tests that a kept row or flow covers, from the redundancy report's candidate list, and the assertions of `shedengine`'s generic routing mechanics (D5, and the record's added entries on report-driven deletion).

The evidence is this one command, run from the worktree root after the package's other cards:
`go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/loomrecipe -out .scratch/test-redundancy-test-cut-loom-plan.md`,
after `rm -f .scratch/test-redundancy-test-cut-loom-plan.md`, since a run whose tags differ from the file's header refuses.
The file is not committed.
Its stderr line `redundancy: ./internal/loomrecipe (<n> tests)` and the report's candidate list are the evidence, never a verdict (D5, `PATTERN-test-speed`).

A listed candidate is deleted only after a hand check that a kept row or flow asserts what it asserts;
candidates are deleted together only when they are all in the report's removable set;
a candidate whose assertions differ is kept, or folded as a row into the test that holds its behaviour.
An assertion that checks only `shedengine`'s routing, independent of the recipe's rows or settings, goes whatever the report says.
Kept under their names: `TestRecipeVariants`, `TestShippedRecipeRules`, the three shed flows, and the guards of `seam_enforcement_test.go` and `overlay_seam_guard_test.go`, whose seeded self-tests may fold into one table per guard (D5).
These files stay, with the tests other text names: `coverage_guard_test.go` (`internal/shedrecipe/entries_simple.go`), `approveseam_test.go` (`internal/loomcli/parity_test.go`), `interruptpolicy_meta_test.go` (`internal/loomshed/interruptpolicy_test.go`), and `recipe_test.go`'s use of `websterengine.ConflictRecordRel` (`cmd/lym/testonlycode_linux_test.go`).
A removed name that other text names has the text updated in the same commit, found by `grep -rn` over the tree outside dated reports (D8);
a `docs/research/no-fake-other-modules/loom-landing.md` row naming a removed helper names its replacement, its verdict kept.
Every helper nothing reads after the deletion goes (D5).
Each deleted test gets its ledger line in the `loomrecipe` section.
The card removes tests and adds none; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Removes loomrecipe tests the report and a hand check show redundant; production code and other packages are untouched.
