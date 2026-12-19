```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped the diff's changes to the Goal points of the decision record.

**Decisions.** The record has a decision record alone and no `Added after Discussion` entries.
- **G1, red-first and review text:** fixes go in as rows or assertions, a new top-level test is allowed only when no package test covers the area and the description names it, and a finding that asks for a test names the table or flow it extends.
- **G2, test count baseline per package:** a static count of top-level tests and subtests beside the cost baseline. A rise fails the gate and `lym gate baseline raise` is the way out. The baseline is read from the parent branch, and lym code does the counting.
- **G3, docs:** `pattern/PATTERN-test-speed.md` and the heddle text the runs read state both rules once and point at the stencil.

**Changes, each mapped to its decision:**
- **C1** `internal/testreach/testcounts.go` (`TestCounts`, `countTests`), `testreach/doc.go`, and the `changedtests_test.go` `wantCounts` rows build G2.
- **C2** `internal/gatecli/testcounts.go`, the `checkBudget` wiring, the `ratchetPolicy.testCounts` field and the `findingPackages` loop in `budget.go`/`ratchet.go` build G2.
- **C3** moves the `redfirst.go` file-set reading into `testFileSets`. It is forced by C2, which shares the reading.
- **C4** in `internal/gateslot` adds `TestCountRise`, `RunRecord.TestCountFindings`, `TestCountFindingLine`, `testCountWayForward` and the edit to `budgetLineWayForward`. It builds G2: the failure and its way out.
- **C5** edits the `baselineraise.go` help text, `gatecli/doc.go` and `budgetdoc.go`. These are forced by C2 and C4, whose rule docs they would otherwise leave stale.
- **C6** renames `budget_integration_test.go` to `TestBudgetFindings_OverAHubsBranches` and extends it. It is the test of G2 and the Done-when's failing gate run.
- **C7** edits `darn-fragment-bug-entry.md`, `loom-fragment-test-economy.md`, `loom-rubric-code-review.md`, `loom-rubric-plan-review.md` and `harden-rubric-review.md`. It builds G1.
- **C8** edits the `PATTERN.md` `PATTERN-test-speed` entry and adds a section to `pattern/PATTERN-test-speed.md`. It builds G3.
- **C9** updates the `docs/overview.md` testreach line. It is forced by C1.

**Decisions, each with the changes that build it:**
- **G1** is built by C7. The discussion-review and fix-check rubrics are unchanged, but each points at `loom-fragment-test-economy.md`, whose review list now carries the "names the table or flow it extends" line. The code rubric reaches that line the same way, after commit 1eee4a8. Covered.
- **G2** is built by C1, C2, C4 and C6, with C3 and C5 forced by them.
- **G3** is built by C8. Grep finds no test-economy or top-level-test text in `internal/heddleengine`, `internal/heddlecli` or `_lym` outside run records. So no shipped heddle text exists to update, and `PATTERN.md` plus the stencil are the texts runs read. This matches what the change description claims. Covered.

**Findings:** none. Every change traces to a Goal point or is forced by a traced change, and every Goal point has changes that build it.

No throwaway repositories created.

Tool calls:
1. Grepped for heddle sources and for the discussion-review and fix-check rubrics' test wording, to judge G1's rubric coverage and G3's heddle text. The manifest had read neither.
2. Listed `internal/heddle*` and grepped heddle and `_lym` files for test-economy wording, to settle whether a shipped heddle text holds the test rules. The manifest had not read it.
