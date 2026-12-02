```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches, and which of those members it leaves wrong.

**Per change: the affected set found, and whether the diff covers it**
- **`counter` interface gains `PackageTimes`:** `goJSONCounter` and `vstestCounter` are the only implementers, and both are updated. Covered.
- **`packageDir` split into `runModules`, `moduleOf` and `packageDir`:** callers are `emptyTierFailure` and `touchedPackages`, both updated. Covered.
- **`tierResult.packageTimes` and `budgetOnly`:** set by `finishTierRun`. Read by `checkBudget`, `budgetRerunVoid` and `report`. Covered.
- **`runEnd.budget` and `budgetOnly`:** read by `budgetRuns.add` in `runTest`. Covered.
- **`RunRecord` gains `BudgetFindings`, `BudgetNotices` and `BudgetRerun`:**
  - `runReport` reads the notices.
  - `farmchoice` reads records for run times through `Launches`, which the re-run stays out of.
  - `runlog_test` round-trips the new fields; tolerant JSON.
  - Covered.
- **`gate report` JSON gains `droppable_exemptions`:** cobra `Long`, `gatecli/doc.go` and `report_test` are updated. `reportcli/raddle.go` `"rows"` is a different report. Covered.
- **Config keys `package_budget_sec` and `package_budget_exempt`:**
  - Updated: template.yaml, `ConfigSpec` (Guard), `configFile`, `decodeConfig`, `templateDefaults` in config_test, gateslot `doc.go` and `PATTERN-test-speed`.
  - Messages use `keyName` and `PackageBudgetExemptKeyName`.
  - `contracts/specs/loom-plan-spec.md` names only `plan_tier0_budget_sec`.
  - Covered.
- **`Config.PackageBudget` (new exported method):** nothing in production or tests calls it. `gateslot/doc.go` and the change description name it. **Not covered** (finding 1).
- **`BudgetLine`, `FindBudgetFindings` and `WithoutBudgetLines`:** readers are:
  - `verifytree/verify.go:648`
  - `gatecli/detachfixer.go:155,218`
  - `websterengine/verifygate.go:490`
  - `weaverengine/verify.go:217`

  `WithoutBudgetLines` now also drops indented finding lines, and `watchdogline_test` asserts that. Covered.
- **`BudgetFindingLine` joins a run's causes in the failure report:**
  - Parsers: `NamedFailedTests` (skips it, asserted) and `FailedTests` (returns false on it).
  - Rerun sites that call `FailedTests` on raw report content: `landingshed/verifygate.go:408` and `loomshed/verifygate.go:252`.
  - Mixed result: **not covered** (finding 2).
- **Budget-only verdict, and Finalize, Webster and Weaver site handling:** owned by the other part (the verifytree side); out of this diff's scope.
- **PATTERN.md `PATTERN-test-speed` entry:** the declared text lands verbatim. The background gains "A package stays within its time budget". Covered.
- **`PATTERN-gate-slot` background (farm lease bullet, line 26):** it doesn't describe the budget re-run, and the diff's re-run adds no new holder kind. No finding.
- **`PATTERN-config-key-names`:** report.go's cobra `Long` spells the keys literally. Existing help text in `cli.go:89` does the same, so this follows the convention. No finding.
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. The diff loosens no assertion: `watchdogline_test`'s `withBudget` and `TestLoadConfig_DropsTierParallelOfUndeclaredTier` (renamed, table kept) still hold their old assertions. No finding.

**Findings**

1. **BLOCKING · design** · `internal/gateslot/config.go:545`
   - `Config.PackageBudget` is a production function with no caller in production code or tests. That breaks `PATTERN-test-only-code` ("every other function is reachable from a `main` package").
   - It also duplicates `budgetPolicy.budgetOf` (`internal/gatecli/budget.go:70`).
   - `internal/gateslot/doc.go:280` and the change description still advertise it.
   - Evidence: a repo-wide grep for `.PackageBudget(` returns no match.
   - Fix: delete the method and its doc and summary mentions, or have `budgetPolicy` call it in place of `budgetOf`.

2. **MEDIUM · design** · `internal/gatecli/budget.go:236` (cause line), read at `internal/gateslot/runlog.go:636-640`
   - A mixed result means a failed test plus a budget finding.
   - The finding line is indented two spaces under its run, and `FailedTests` returns `ok=false` on any two-space line that is not `<pkg> <test>:`.
   - So `landingshed/verifygate.go:408` and `loomshed/verifygate.go:252` no longer rerun the named failed tests alone. They fall back to the whole verify command.
   - D4 says a mixed result "takes the existing path with its budget findings kept out of it". D4 also says a whole-command rerun re-judges D3's measurement outside D3.
   - The new `watchdogline_test` case only asserts the budget-only report, where `false` is correct.
   - Fix: have `FailedTests` pass over a `budgetFindingPrefix` cause line, as `NamedFailedTests` does. Add a mixed-report row asserting that `FailedTests` names `TestA` with `ok=true`.

Outside this lens: the farm budget re-run on local slots that D3 contradicts is written into `gatecli/doc.go` and the `runFarm` doc. That is for the handler or the scope lens.

**Tool calls**
1. A grep for counter implementers, `.PackageBudget(` callers, mentions of the key and readers of `gate report` JSON. My context had only the definitions, not the repo-wide callers.
2. A grep for callers of `WithoutBudgetLines` and `FindBudgetFindings`, any checker for `PATTERN-test-only-code`, and the two pattern backgrounds. Neither the cross-package readers nor the backgrounds were in my context.
3. `pattern/PATTERN-gate-slot.md` lines 18–40 and the literal key names in the cobra help text. I needed the farm-lease background text and the key-name convention in help text.
4. A grep for callers of `FailedTests` and `NamedFailedTests`, plus their heads. The rerun sites' parsers were not in my context.
5. Read of `internal/gateslot/runlog.go` lines 600–699, to see how `FailedTests` treats an indented cause line.

I created no throwaway repositories.
