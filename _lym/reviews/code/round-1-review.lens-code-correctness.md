```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch the diff adds or changes against a concrete input.

**Per-branch list**

1. `fixedExit`, `result.Gate == nil` (a skipped fix): `terminal` is false and the old path runs; the hand-on is BudgetExempt. Correct.
2. `fixedExit`, gate passed: `terminal` is false and the hand-on is BudgetExempt. Correct.
3. `fixedExit`, gate failed with an empty `Reason` (re-prompts spent): it archives, returns a counted Stuck and sets `StuckGateAttempts`, as before. Correct.
4. `fixedExit`, gate failed with `Reason` set from a budget-only verify (`verifygate.go:240`, `verifyFailureFindings`). It archives nothing, sets Halt, clears BudgetExempt and leaves StuckCause empty. In `shedengine/run.go:422-428` that becomes a blocked halt, budget-exempt through `appendHistory`. Resume re-calls the row, `highestCompleteRound` sees the round complete with no verdict, and it hands a BudgetExempt Stuck to the Bouncer. Control flow is correct, but the reason text is wrong (F2, F3).
5. `fixedExit`, gate failed with `Reason` set from an Unjudged verify (runner crash or memory pressure): the same control flow, and the reason contradicts itself (F1).
6. `fixedExit`, terminal gate with ctx cancelled after the fixer finished: `cancelErr` returns before the Warn and before the Halt pointer is built. The next call hands the round to judgment and the stop is never reported (F4).
7. `fixedExit`, terminal gate whose fixer report fails its own format gate entry in the same arrival: a terminal result finalizes at once with no re-prompt (`gate.go:41-47`). The kept round can hold a report that never passed the fixer-report gate. `roundComplete` checks only that the file exists, so the Bouncer judges it (F5).
8. `terminalGateStop("")` returns "". `terminalGateStop` with no "\n\n" returns the whole reason folded to one line. With `repairReportBeforeGate`'s suffix, that text follows a "\n\n" and is cut off. All correct.
9. Resume entry through the review row, `lym shed goto --to Code-Burler-Review`: `burlerreview.go:345-347` hands an unjudged round on to the fix row, which hands it to the Bouncer. No duplicate round and no bounce counted. Correct.
10. Resumed live fixer (`probeLiveFix`, OutcomeDone) reaches `fixedExit` and behaves as cases 1–7. Correct.

**Findings**

- **F1.** MEDIUM, design. `internal/shedadapters/burlerfix.go:480`. For an Unjudged stop, the halt reason states two opposite effects of a resume. The stop text from `loomshed/verifygate.go` (`res.Unjudged()` arm of `verifyFailureFindings`) says "resuming it runs the gate again". The suffix this diff adds says "a resume … hands the finished fix to judgment". At this row a resume hands the round to the Bouncer and does not run the fix gate again (`burlerfix.go:275-281`). The parent is told a resume re-checks a tree that no test judged, and it does not. Evidence: `verifygate.go` `verifyFailureFindings` Unjudged arm; `burlerfix.go:275-281`, `480`.
- **F2.** MEDIUM, design. `burlerfix.go:487-490` (`terminalGateStop`). Cutting at the first paragraph drops the `Full log: &lt;path&gt;` paragraph. The kept paragraph still tells the parent "each package's budget finding line in the output names what rose", so the halt points at an output it no longer names. The gate's findings file dies with the run dir (`gate.go:189-192`), so the log path is reachable nowhere else from the halt. Evidence: `verifygate.go` `verifyFailureFindings` (`Fprintf "\n\nFull log: %s\n"`), `verify.go` `BudgetAdvice`.
- **F3.** BLOCKING, design. `burlerfix.go:480`, test `burlerfix_test.go` `budgetStop`. The real budget stop carries no measured or allowed counts. `Result.BudgetFindings` holds only the package import paths from `gateslot.FindBudgetFindings` (`budgetrecord.go:201-215`, built at `:138` from `named` package paths). The counts sit only on the `gate test: budget finding:` log lines, which the halt reason drops. The test's synthetic `internal/landingshed: 2845 git calls over its cost baseline of 2194` is text `verifyFailureFindings` never produces, so the halt does not carry the counts the record's Idea asks for, and the test passes on input the code never sees. Evidence: `verify.go:122-125`, `:172`; `budgetrecord.go:138`, `:207-215`.
- **F4.** LOW, design. `burlerfix.go:460-462` with `477-481`. When a terminal gate meets a cancellation observed after the fixer finished, the function returns the cancel error before the Halt, the reason and even the Warn log. The run pauses, and on resume `Call` hands the kept round to judgment (`:275-281`). The terminal stop is never reported, so the run goes on as if the gate had passed. Evidence: `burlerfix.go:451-462`, `477-481`.
- **F5.** MEDIUM, design. `burlerfix.go:451-481`. A terminal verify result finalizes the fixer run with no re-prompt (`gate.go:41-47`). The fixer-report gate entry, which `fixTable` appends after the verify entry (`burlerengine/fix.go:90-95`), never gets to make the fixer repair a malformed report. The halt keeps the round anyway. `roundComplete` checks only that the report exists (`burler.go:49-58`), so after a resume the Bouncer judges a round whose report never passed its gate. At the halt itself, `sendHandedFindings` only logs a Warn on a parse failure (`burlerfix.go:136-138`). Evidence: `gate.go:41-47`, `fix.go:90-95`, `burler.go:49-58`.

**Tool calls** (no throwaway repositories created)

1. grep of `shuttleengine/doc.go` for "arrival": to learn when a gated run evaluates its gate, which my context lacked.
2. grep of `shuttleengine/wait.go` for "arriv": same question, since the doc grep was thin.
3. `sed` of `wait.go:1250-1275` and `40-64`: whether a gated Done needs the output files present, which bears on whether the fixer report exists at a terminal halt.
4. grep of `shedadapters/burlerreview.go` for the unjudged hand-on: the goto-to-review resume path, one hop beyond the manifest.
