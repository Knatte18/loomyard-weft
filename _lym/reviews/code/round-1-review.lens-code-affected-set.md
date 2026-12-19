```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines they touch.

**The affected set, per change:**

1. **A test-count finding fails a run as a budget-only result** (`budgetOnly` set; its line carries `budgetFindingPrefix`; `findingPackages` names its package in the closing budget line).
   - Readers that parse the line or the record:
     - `gateslot.FindBudgetFindings` and the runlog drop at `runlog.go:608`: covered, since the prefix is shared.
     - `detachfixer.endedBudgetOnly`: covered.
     - `budgetRuns`: covered.
   - Texts shown to whoever acts on the stop:
     - `verifytree.BudgetStopLead` (`verify.go:179`) and `BudgetAdviceReturning` (`verify.go:214`): **not covered**. Webster, landing, weaver and `webstercli` all pass these on.
   - Doc comments that describe the budget-only class as "time budget or cost baseline": **not covered**. They sit in `landingshed`, `websterengine`, `weaverengine`, `webstercli`, `detachfixer`, `loomshed/verifygate.go:108`, `gateslot/doc.go:264` and `budgetrecord.go:156,188,332`.
2. **New record key `test_count_findings`** (`RunRecord.TestCountFindings`).
   - Readers: `findingPackages`, which is covered.
   - No other Go reader reads the finding slices, and the key is tolerant (`omitempty`). `lym gate report` reads no finding slice. Covered.
3. **`lym gate baseline raise` now also lifts a test-count finding.**
   - Help text: covered in `baselineraise.go`.
   - Package doc: `gatecli/doc.go` covered.
   - `budgetdoc.go`: covered.
   - `PATTERN-test-speed.md`: the new section covers it, and the raise bullet at line ~399 is still true.
   - `docs/overview.md:346` still describes `lym gate baseline raise` as "the stated rise of test packages' cost": **not covered**.
   - `docs/overview.md:448` (`gateslot` entry: "the test packages' cost baselines"): a minor point, folded into the same finding.
4. **`internal/testreach` counts tests** (`TestCounts`).
   - `docs/overview.md:105`: covered.
   - `testreach/doc.go`: covered.
   - Test rows: covered.
5. **`changedTestsAt` split into `testFileSets`.**
   - Callers are `changedTestsAt` and `readTestCounts`: both covered. No other caller.
6. **Texts:**
   - Test-economy stencil, bug-entry fragment, code, plan and harden rubrics: covered.
   - The `PATTERN.md` entry and the background file: covered.
   - The bug-entry fragment states the count without its Go-only condition: **not covered**. See finding 4.
   - No `Pattern-Departure:` or `Loosened-Check:` trailers in the range, and none needed.
   - The directive declares no PATTERN changes, so no landing check applies.

**Findings:**

1. **MEDIUM / consistency.** `internal/verifytree/verify.go:179` and `:214`. When a webster, landing or weaver verify stops on a test-count finding alone, the run is told its packages are "over their time budget or their cost baseline". It is also sent back to "cut each named package's tests to a few broad ones … or, for a cost the change must raise, state it". That way forward names neither the row-or-assertion fix nor a raise for a test count. The diff updated the gate's own `budgetLineWayForward` (`budgetrecord.go`) but not this stop text, which every stop path passes on. Evidence: `verify.go:173-214`, called at `websterengine/verifygate.go:535`.
2. **LOW / consistency.** Several doc comments still define the budget-only class, the budget line or the finding prefix as time-or-cost only, now that a test-count finding is a third kind:
   - `internal/gateslot/budgetrecord.go:156` (`budgetFindingPrefix`: "of its time or of its cost")
   - `budgetrecord.go:188` (`BudgetLine`)
   - `budgetrecord.go:332`
   - `internal/gateslot/doc.go:264`

   The same wording sits in the comments of `landingshed` (`handback.go:42,82`, `verifygate.go:65,335,518,652`, `finalize.go:1091`, `finalize_batch.go:165,420,518`, `doc.go:161`), `websterengine/doc.go:290`, `verifygate.go:230`, `weaverengine/doc.go:58`, `strand.go:174,211`, `verify.go:163`, `webstercli/verify.go:10,53` (the last is help text), `detachfixer.go:110` and `loomshed/verifygate.go:108`. Evidence: the grep results above.
3. **LOW / consistency.** `docs/overview.md:346` still describes `lym gate baseline raise` as "the stated rise of test packages' cost". The verb now also states a test-count rise, and the diff edited this same file. Line 448's `gateslot` entry likewise names only cost baselines, though the package now holds `TestCountRise` and `TestCountFindingLine`. Evidence: `docs/overview.md:346,448`; `baselineraise.go` in diff piece 006.
4. **LOW / consistency.** `contracts/stencils/darn/darn-fragment-bug-entry.md:13-14` says without condition that "The gate fails a package whose tests outnumber the merge base's". The count runs only for Go packages, and only in a call inside a hub with the ratchet on, outside a guard run. The test-economy stencil qualifies the same rule with "Where the gate counts tests", and the rest of the fragment speaks in terms of language rows, so on a non-Go hub this sentence misstates what the gate does. Evidence: diff piece 002 lines 24-28; `testcounts.go:27`; `budget.go:253` (`packageTimes == nil` returns early).

Tool calls:
1. Grep for time-or-cost wording across internal, contracts, pattern and docs: my context lacked the full set of texts describing the budget-only class.
2. Grep of the gatefix, webster, weaver, landing and darn stencils, plus `PATTERN-test-speed`, for budget and raise wording: to find stencil and background texts beyond the manifest.
3. `PATTERN-test-speed.md` lines 380-405, plus report and help-text grep: to check the existing raise bullet and whether `lym gate report` reads the finding slices.
4. Grep of `docs/overview.md` for the touched packages: the manifest held only the diff's `testreach` line.

No throwaway repositories created.
