---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/verifytree/verify_crash_integration_test.go:59
    summary: The crash table's rows now share one scratch repo and verify directory, but its loop ignores t.Run's result, so a failed row does not end the flow as the board entry's Scope asks.
    fix: "In TestVerify_ReadsTheRunnerCrashAndTimeoutLines, replace `t.Run(tt.name, func(t *testing.T) { ... })` with `if !t.Run(tt.name, func(t *testing.T) { ... }) { return }`, the form TestVerify_CommandEnvAndPauseHold uses at verify_integration_test.go:820-824. Extend the test's doc comment line 20 to say a failed row ends the test, as the pause table's doc does at verify_integration_test.go:597."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Design decisions
    summary: The wall-time sentence claims the package's wall time barely moves but gives no before figure, which the rubric's agreement-claim rule requires.
    fix: "In _lym/landing/summary.md, under Design decisions, replace `The rows are short, so the package's wall time barely moves: the after run took 5.1 s.` with a sentence that compares no times, such as `The rows are short, so running them in order costs little time.` Or replace it with the CPU figures `lym gate report`'s package_costs holds for tier2 on septim: baseline cpu_seconds 0.608 and latest user_seconds 0.398 plus system_seconds 0.145. Unverified: the 5.1 s figure, which no tier_runs entry of the slug's report shows as this package's wall time."
---

The diff does what the board entry asks.
The pause-hold rows, the strand-name check and the crash-line rows each built a scratch repository per row.
They now share one repository per table, which removes 17 repository builds.
`lym gate report` confirms the summary's figures: a tier2 baseline of 291 processes and 291 git calls, and a latest tier2 run of 206 and 206 on `septim`.
This machine is `Neve`, so the after call ran on the farm, as the Measure section asks.
The package drops from 8 top-level tests to 7.
No production code changes.
Every assertion of the old strand-name test survives word for word as the first row of `TestVerify_CommandEnvAndPauseHold`.

On shared state, I checked each focus question against `Verify`, `runAndRecord` and `nextLogPath` in `verify.go`:

- Each pause row gets its own verify directory from `NewPaths(worktree, t.TempDir())`, so its record, marker and log numbering (`verify-1.log`, `verify-2.log`) stay per row.
- `dirty()` removes its stray file in the row's cleanup, and the row has already read `<-out` by then.
- No row commits, so HEAD and its tree stay the same for every row.
- The two `t.Setenv` variables are stripped from every command's environment at `verify.go:540`. `NewPauseHold` and `pauserecord` read no environment variable.
- A crash row's command always exits non-zero, so it writes no record and leaves no marker. Each row parses only its own new log, and the newest log is never pruned.
- Running the crash rows in order is needed: concurrent `nextLogPath` calls on one directory could pick the same log name.

### [LOW] The crash table runs on after a failed row

**Location:** `internal/verifytree/verify_crash_integration_test.go:59`

**Issue:** The board entry's Scope says that where a fixture is reused, "a failed step ends its flow".
The crash table now reuses one fixture, but its loop ignores `t.Run`'s result.
The pause table does end on a failed row.
The correctness lens showed that no crash row leaves state a later row reads, so a failure cannot spread.
The gap is a departure from the stated rule and from the sibling table, which is why this is LOW and not the MEDIUM the scope lens proposed.

### [LOW] The wall-time claim has no before figure

**Location:** `_lym/landing/summary.md#Design decisions`

**Issue:** "the package's wall time barely moves" compares the after run with the before run, but the summary gives only the after figure, 5.1 s.
The rubric requires before and after figures for an agreement claim.
I could not confirm the 5.1 s figure through `lym gate report`.

## Rejected

- Scope lens finding 2, which asked to fold the four remaining per-test repositories: the board entry asks for "a few ordered flows that build each once", and four tests each building one repository meets that.
  The rows that built one repository each are all folded, and the summary says why `TestVerify_PerCommandRecord` and `TestVerify_Scenario` stay as they are.
  Merging the crash table into `TestVerify_Scenario` would save one six-call build out of 206 calls, which is the kind of small saving the entry's last Scope bullet says to leave out.
- The 85-call drop is less than the 17 × 6 the code's `newScratch` implies.
  The before figure is the cost ratchet's baseline, which only moves down, so it can trail the base tree.
  The Measure section names that baseline as the before figure, so the summary follows the answer key.
  This is no defect in the diff.
