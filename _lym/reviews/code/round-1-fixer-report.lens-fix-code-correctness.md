```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code from my context, as the fix-code-correctness lens.

**LOW: `fixerReportParses` is weaker than the gate check it stands in for**
- Changed text: `internal/shedadapters/burlerfix.go`, `fixerReportParses` and its use in `haltOnTerminalGate`.
- Summary: the check only asks whether `ParseFixerReport` accepts the file. The skipped fixer-report gate entry that never ran (`FixerReportGateEntry(report, review, routed)`, `internal/burlerengine/fix.go:95`) also compares the report with the review.
- Evidence: a report that parses but lacks a disposition for a finding is kept on a budget stop. A resume then hands it to the Bouncer, and F6's premise (a report that never passed its gate) survives in that narrower case.
- Impact is small, since the engine's own tests treat a missing disposition as "let through, not failed".

**LOW: the budget stop is detected anywhere in the reason, not in its first paragraph**
- Changed text: `strings.Contains(result.Gate.Reason, verifytree.BudgetStopLead)` in `haltOnTerminalGate`.
- Summary: `Reason` holds the whole findings text, including quoted log paragraphs. Only the first paragraph states the stop.
- Evidence: `terminalGateStop` already cuts to the first paragraph. Testing `BudgetStopLead` on that cut would match what the halt reports.
- A false positive needs the lead text inside a quoted unjudged log, which is improbable.

No other findings. I ran these cases and each held:
- **F5 skipped terminal result** (`Gate{Reason}`, `Attempts` 0, no `Entries`):
  - A budget stop with the report parsing keeps the round.
  - An unjudged stop archives the fixer report alone, and a resume re-runs `checkGates` through `Fix`.
- **`checkGates` named returns:** the inner `err` shadow is harmless because every return is explicit. The only caller, `Fix`, is updated.
- **`terminalGateStop`:**
  - It trims the final period, then adds `; full log: <path>` only when a `Full log:` line exists.
  - The halt reason reads correctly with and without it.
- **F7:** a terminal stop returns the Halt before any `cancelErr`. `archiveReport` swaps in the cancellation reason when `ctx` is done, which is harmless.
- **`BudgetFindingLines`:** it handles indented lines and CR, and cuts at `; way forward: `. The `verifyFailureFindings` budget-only arm keeps the way forward after the counts.
- **F2 verbs:**
  - An empty `GotoVerb` or `ResumeVerb` defaults to the loom verbs, so loom and the existing tests are unchanged.
  - Batten sets both on `Env`, and `entries_burler.go` passes them through.
- **Test red-checks:** each added row failed with its defect in place, and the run showed it.
  - The `if false &&` break failed the unjudged-stop row.
  - The log-path break failed every halt row.
  - Hard-coding the loom verbs failed the batten row.
  - The `checkGates` break failed the terminal skip row.
  - The counts break failed the `loomshed` row.
- **Untested behaviour:** the F7 cancellation case and the unparsable-report-versus-budget split are only partly covered. The unparsable-report row covers the split, and F7 has no row, which is acceptable under test economy.

I made no further tool calls, and created no throwaway repository.
