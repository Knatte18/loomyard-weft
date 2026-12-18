```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: find everything outside the diff's lines that its changed signatures, outputs, keys and behaviours force, and report each member the diff leaves wrong.

**Per change: the affected set, and whether it is covered**

1. **`gateslot.BudgetLine` signature and budget-line format** (new `tests changed:` clause)
   - Callers: `gatecli/budget.go` `budgetRuns.printLine` is updated.
   - Tests: `gateslot/watchdogline_test.go` is updated.
   - Line-format fixtures still in the old format parse unchanged, since the parser cuts the clauses in order: `gatecli/cardfixer_test.go:391,412`, `websterengine/verifygate_test.go:466`, `weaverengine/run_test.go:898` and `gatecli/budget_integration_test.go:79` (substring check).
   - Docs: `gateslot/doc.go`, the `FindBudgetFindings` doc and `budgetdoc.go` are updated. Covered.
2. **`gateslot.FindBudgetFindings` return shape** (`BudgetLineFacts`)
   - Callers: `gatecli/detachfixer.go:159` and `verifytree/verify.go` `budgetLine` are updated.
   - `PATTERN-sole-parsers` does not list this line. Covered.
3. **`verifytree.Result.BudgetStop` text** (new suffix)
   - Composers: `landingshed/verifygate.go:560,629`, `loomshed/verifygate.go:355`, `websterengine/verifygate.go:535`, `weaverengine/strand.go:214`, `webstercli/verify.go:106`. All embed `BudgetStop()` whole, so each picks up the suffix.
   - Tests assert substrings that end before the suffix: `loomshed/verifygate_test.go:78`, `websterengine/verifygate_test.go:387`, `landingshed/fixerrun_test.go:445`, `landingshed/verifygate_test.go:300`, `weaverengine/run_test.go:872`. They still hold.
   - `verifytree/doc.go` is updated. Covered.
4. **`gateslot.RisesText` wording and decimals**
   - Producers: `CostFindingLine`, `ratchet.go` `costNoticeLine`, the re-run-within notice and the new loaded notice all route through it.
   - Old-wording quotations: only the new test's comment, plus a research data JSON in `docs/research/...` that is a measurement record. Covered.
5. **`RunRecord.CostUnconfirmed`** (new `cost_unconfirmed` key)
   - Writer: `ratchet.go:246`. Reader: `run.go:887` (`budgetUnconfirmed`).
   - `gatecli/report.go:267` reads only `BudgetNotices` and shows no cost notice lists, so nothing there needs it.
   - The key is `omitempty`, which fits `PATTERN-tolerant-records`. Covered.
6. **Behaviour: a CPU rise that its re-run repeats on a loaded host now passes**
   - `budgetdoc.go` and the `checkCosts` and `confirmed` docs are updated.
   - `pattern/PATTERN-test-speed.md:361-366` is **not covered** (F1).
   - The `package_cpu_factor` comment at `internal/gateslot/template.yaml:8` is **not covered** (F2).
   - Baseline folding (`gateslot/baseline.go` `foldPackage`) keeps the lower CPU time, so a pass now kept from a loaded host cannot raise a baseline. Covered.
7. **Behaviour: `touchedDirs` now records `touchedTests`**
   - The other writer of `touched`, `farmroute_integration_linux_test.go:444`, leaves `touchedTests` nil, and a nil map reads false, which is safe.
   - `langtable.IsAnyTestFile` is used, with no hard-coded pattern, which fits `PATTERN-language-table`. Covered.
8. **Commit messages**: `Root-Cause:` trailers are on b0f1e17 and a54803e, and there are no `Pattern-Departure:` or `Loosened-Check:` trailers.
   - The `verify_crash_integration_test.go` row switched to the new format, but the old-format no-other-failure parse is still held by the `watchdogline_test.go` row "the line alone with no other failure". No loosening.
9. **Declared PATTERN changes**: none declared, and none needed. **Stencil wording**: no stencil changed.

**Findings**

- **F1 — MEDIUM, consistency.** Location: `pattern/PATTERN-test-speed.md:361-366`.
  - The cost-baseline background still says a touched package's rise fails the call for measures past their allowance in both runs, "or CPU time past `gate.package_cpu_factor` times its baseline on the same machine".
  - It does not carry the new rule: such a CPU rise repeated on a re-run while other work kept half the host's CPU time busy passes with a notice and is not carried.
  - The time-budget section of the same file (lines 322-325) states the equivalent rule for wall time. The repository's rule document is left contradicting `ratchet.go:201-204` and `budgetdoc.go:67-69`.
- **F2 — LOW, consistency.** Location: `internal/gateslot/template.yaml:8`.
  - The shipped `package_cpu_factor` comment says CPU time "may rise over its baseline on the same machine before lym gate test fails a call that touches it".
  - After this diff, a rise its re-run repeats on a loaded host passes unconfirmed (`ratchet.go:201-204`). The key's comment leaves that exception out.

**Tool calls**

1. Grep for test and doc assertions of the stop text and cost record keys: my context lacked the test sites that assert `BudgetStop` substrings.
2. Grep for docs and readers of "unconfirmed" and loaded-host wording, plus other `BudgetNotices` readers: I needed rule documents and report readers beyond the manifest.
3. Read `report.go:245-300`, `PATTERN-test-speed.md` grep and `gate-farm.md` grep: I needed to confirm whether `lym gate report` reads the cost lists and where the cost rule is documented.
4. Read `PATTERN-test-speed.md:315-372`: the full text of the cost-baseline rule, to judge whether the diff left it stale.

I created no throwaway repositories.
