```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list everything that reads or describes it and whether the diff updated it.

**Per change: the affected set, covered or not**

- **`gateslot.FindBudgetFindings`, `WithoutBudgetLines` and their prefix constants:**
  - Readers are `verifytree.budgetFindings` (`internal/verifytree/verify.go:648`), `gatecli.endedBudgetOnly` and `fixAndRerun` (`internal/gatecli/detachfixer.go:155,218`). All are covered.
  - The docs are `internal/gateslot/doc.go` and the `runlog.go` header, both updated.
  - The test is `TestWatchdogLine`, updated.
  - `pattern/PATTERN-sole-parsers.md` lists no gate log line, so it needs no entry. Covered.
- **New `verifytree.Result` fields `BudgetFindings`/`OtherFailuresStand` and the methods `BudgetOnly`, `BudgetStop`, `BudgetAdvice`, `CarriedBudget`:**
  - Every non-test reader of `Unjudged()` outside verifytree was checked (grep over `internal`). Landingshed, loomshed's verify gate, websterengine, weaverengine `verify.go`/`strand.go`, webstercli and gatecli all branch on budget-only as well. Covered.
  - Some `Unjudged()` readers do not branch on budget-only:
    - In `loomshed/redfirstgate.go:215,226,255`, a budget-only result's exit code falls to the terminal default branch.
    - `loomshed/verifygate.go:245` (`namedFailures`) only collects failed test names.
  - Neither reaches a rerun or a fixer on a budget-only result. Covered.
  - `internal/verifytree/doc.go` is updated. Covered.
- **`verifytree.RemovePass`:**
  - Callers are landingshed `newVerifyGate`'s `dropPass`, websterengine `NewVerifyGate`'s `dropPass`, and weaverengine `RunDeps.dropPass`.
  - `nilLegal` in `internal/testkit/envkit/envkit.go` gained `WeaverDeps.DropPass`.
  - The verifytree doc is updated, and `TestVerify_PerCommandRecord` is updated. Covered.
- **landingshed `check`/`checkResult`/`checkHead` return renamed from `unjudged` to `halting`:**
  - Callers are `finalize.go` `gateAndFix`, `parentalign.go` `Call`, `prreview.go` `gateBeforeRestart` and `gateHead`, and `fixerrun.go` `judge`. All are updated, and so are their doc comments.
  - Tests `TestVerifyGate_CheckMapsVerifyResult` and `TestVerifyGate_RerunsATestFailureOnce` are updated. Covered.
- **`fixerEndUnjudged "unjudged"` renamed to `fixerEndGateHalt "gate-halt"`, and `fixerOutcome.unjudged` to `gateHalt`:**
  - The value is only logged (`fixerrun.go:208`) and is not persisted in any record.
  - The grep finds no remaining `fixerEndUnjudged` or `outcome.unjudged`.
  - The one `"unjudged"` string left (`internal/shedadapters/circling_test.go:309`) is unrelated.
  - `TestFixerRun_Outcomes` is updated. Covered.
- **`bisectBatch` signature now `(end, givenUp)`:**
  - Its only caller, `leadBatch` (`finalize_batch.go:165`), is updated, and so is the landingshed doc. Covered.
- **weaverengine `verifyOutcome.Unjudged` renamed to `Halts`:**
  - Its only reader, `run.go:751`, is updated, and so is the weaverengine doc. Covered.
- **weaverengine `RunDeps.DropPass`:**
  - The fixture `run_fixture_test.go` and the envkit `nilLegal` table are updated. Covered.
- **websterengine `verifyGateSeams.dropPass` and `verifyGateBudgetFindingsPrefix`:**
  - `NewVerifyGate` wires it, the test fake `gateFake.seams` sets it, and `verifyGateStuckReason` reads the prefix.
  - The websterengine doc is updated. Covered.
- **loomshed verify gate `Terminal` and `verifyFailureFindings` budget case:**
  - The function doc is updated and `TestVerifyFailureFindings` is updated.
  - `internal/loomshed/doc.go` has no verify-gate terminal rule to update (line 83 is the red-first check). Covered.
- **gatecli `endedBudgetOnly` and the cleaned fixer report:**
  - `internal/gatecli/doc.go` (around line 878) and `TestRunWithFixer` are updated. Covered.
- **webstercli `runVerify` budget-only error envelope:**
  - The file header (`internal/webstercli/verify.go:1-8`) and the verb's Long help (`verify.go:36-44`) describe every refusal class but not this one. **Not covered.**
- **Commit trailers:** no commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
  - No assertion in a test that exists at the review base was widened. The landingshed `crashed`→`halting` rename and the websterengine move from literal phrases to per-row `want*` fields keep the same checks.
  - No trailer is needed. Covered.
- **Declared PATTERN changes:** this round's directive declares none, so there is nothing to check.
- **Repository rules checked:** `PATTERN-config-key-names` (no config key named), `PATTERN-refusal-way-forward` (the way forward names sending the run back and resuming, not a denied step) and `PATTERN-test-only-code` (`WithoutBudgetLines` and `CarriedBudget` have production callers). No violation found.

**Findings**

1. **LOW · consistency · `internal/webstercli/verify.go:1-8` and `:36-44`.** The file header and the help text of `lym webster verify` still describe only the dirty, failing, config and unjudged outcomes. They omit the new refusal for a command whose only failures are test packages over their time budget, which the diff adds at `verify.go:95-99`.
   - Evidence: the header at `verify.go:7-8` ("A command that judged no code … is an error envelope too") and the help text at `verify.go:42-44` list no budget-only case, while the new branch at `verify.go:95` returns `output.ErrFields`. The help text is the user-facing description of the verb's refusals.
   - Fix: add one sentence to each saying that a command whose only failures are test packages over their time budget is refused. The refusal names the packages under `findings.budget_findings` and gives the way forward of sending the run back to cut those packages' tests.

**Tool calls**

1. Grepped for `fixerEndUnjudged`, `outcome.unjudged`, `out.Unjudged` and `"unjudged"`, plus budget-line mentions in PATTERN, pattern and specs. My context did not show whether the renamed symbols or the line format had stale readers.
2. Grepped `pattern/PATTERN-sole-parsers.md`, the specs, and weaverengine's `verifyOutcome` and `Halts` readers. I needed to know whether the sole-parsers rule or a spec registers gate log lines, and every reader of the renamed field.
3. Grepped the package docs for `unjudged` and for other `Unjudged()` readers outside the changed packages, which my context did not list.
4. Grepped the loomshed and webstercli docs for terminal and no-fixer rules, to find doc members describing the halt classes.
5. Read `internal/webstercli/verify.go` lines 1-12 and 36-52, the file header and help text, which the diff piece did not show.

I created no throwaway repository.
