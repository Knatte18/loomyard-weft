```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens code-scope).

**Decisions** (the record is alone, with no `Added after Discussion` entries)
- **G1 (#550):** put the stopping run's failure lines and its way forward into the `Code-Burler-Fix` halt reason. Built by C1 and pinned by C3.
- **G2 (#551):** put the gate's failure sentence and way forward into that reason, after or in place of the merge sentence. Built by C1, which places them after the merge sentence, and pinned by C3.

**Changes**
- **C1, `terminalGateStop` body** (`internal/shedadapters/burlerfix.go:600-609`): traces to G1 and G2.
  - It keeps everything ahead of `\n\nFull log: `.
  - For a budget stop, that text holds the named packages, the `BudgetFindingLines` counts and `way forward:` (`verifyFailureFindings`, `internal/loomshed/verifygate.go`).
  - For an unjudged stop, it holds the stop, `res.Detail` and the resume advice.
  - The `Failure lines:` section after the log path is still dropped. For a budget stop it adds only the closing failed-runs line, because the counts are already in the lead. G1's "failure lines" are therefore met.
- **C2, `terminalGateStop` doc comment** (`burlerfix.go:596-599`): forced by C1, since the old text described the first-paragraph cut.
- **C3, new table row for a budget stop behind a merge note** (`internal/shedadapters/burlerfix_test.go:404-411`): forced by C1, as the case that would have caught the bug. It is a row in an existing table, not a new test.
- **C4, `budgetStopClause` without the extra space** (`burlerfix_test.go:359`): forced by C3. `terminalGateStop` collapses whitespace, so the row's `wantReason` could not match a doubled space.
- **C5, behaviour effect with no hunk of its own:** a budget stop behind a merge note now matches `verifytree.BudgetStopLead` in `haltOnTerminalGate`. The round is kept when the fixer report passes its check.
  - This follows from C1, because the check reads the same `stop` string.
  - It matches the function's existing documented rule for budget stops (`burlerfix.go:554-559`).
  - The commit message and the change description both state it, so it is not unrequested scope.

The board entry's `touches` also lists `internal/verifytree`, which the diff leaves alone. No goal point asks for a change there, so that is no gap.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.
