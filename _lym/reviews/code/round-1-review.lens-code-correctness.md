```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each changed function and branch of the diff on concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `IsLeakedProcessLine`, run on `"    tmuxkit: process 4242 left running by the package in /tmp/x: [...]"`, on `""`, on the machine-finding line and on `"tmuxkit: process 1 killed"`: correct. It returns true, false, false, false. The machine-finding line opens `tmuxkit: machine finding`, so the prefix does not match.
- `leakedOutsideAnyTest`, run on the outside-any-test header as the last report line (`report[i+1:]` is empty): correct, false. Run on a following blank line or a `failureReportEnd` line, which have no 4-space indent: correct, false, and the scan stays inside the report. Run with the hidden-count line `    ... 3 more lines of this failure;` before the leak line: correct, it keeps scanning.
- `leakedOutsideAnyTest` on the header, then `    WARNING: DATA RACE …`, then the leak line: **wrong against its contract**. It returns true. The code accepts any leak line among the package's lines, but the callers' docs say "only failure there". See finding 1.
- `failedTargets(log, true)`, leaked package under `vet tier1`: correct. With `tier < 0` it returns `nil, false`.
- `failedTargets(log, true)`, leaked package as the only item of a tier: correct. `named` is incremented, so the next run header and the closing check pass.
- `failedTargets(log, true)`, the same leaked package reported twice under one tier: correct. `slices.Contains` deduplicates it.
- `failedTargets(log, false)`: correct. Unchanged from the old `FailedTests`, so loomshed's `namedFailures` behaves as before.
- `failedTargets` with a report cut line (`... N more lines cut`): correct. It reaches the default case, `reportRunTier` fails, and it returns false.
- `TierRunFailures`, leaked package above the report's cut line with the leak line below it: correct, and the safe direction. `leakedOutsideAnyTest` stops at the unindented cut line, the result is false and nothing is rerun.
- `TierRunFailures`, leak line beyond `failureShownLines` (8) in a shortened report: correct and safe. The line is hidden, the result is false and nothing is rerun.
- `capLine` at 300 bytes: correct. The prefix and the mid-marker fall within about 60 characters, so recognition never changes.
- `FailedTestsCall`, `[{1,c,""},{0,b,""},{0,a,TestA}]`: correct. It renders tier0's named-tests call, then tier0's whole-package call, then tier1's whole-package call, joined by `&&`.
- `FailedTestsCall` with named tests only: identical to the old output. With `failed` empty: refused as before.
- `FailedTestsCall`, the same package named for a test and whole in one tier: not reachable. The counter adds no package-level failure once a test in that package failed.
- `uniqueSorted[T cmp.Ordered]`: correct for both `int` and `string`.
- `rerunTestFailure`, leaked-only report, where the rerun passes: correct. `onFlakyPass` gets `tier0 pkg, failed outside any test` and the pass comes back.
- `rerunTestFailure`, `TierRunFailures` true but `RerunTargets` false (a cause line beside the failure): correct. It falls back to rerunning the whole command, which is the existing path.
- `rerunTestFailure`, `FailedTestsCall` error: correct. It logs a warning and reruns the command.
- `gateAndFix` spent case with `Judged=""`: correct, `repairedEarlier=false`.
- `gateAndFix` spent case with `Judged` set and every attempt spent on the earlier failure: correct.
- `gateAndFix` spent case with `Judged` set where fixer turns were spent on the current failure, then a resume: **wrong**. See finding 2.
- `failAsCulprit` spent case: the same derivation and the same exposure as `gateAndFix`. See finding 2.
- `runFixer`'s `fixerEndSpent` → `endSpent(outcome.spent)`: correct. `repairedEarlier` is false, and the fixer did run on the current failure.
- `endSpent` with `Baseline=""`: correct. The clause is left out where it used to read `none`.
- `endSpent` with `Baseline==head`, after a rebase: correct, the clause is left out.
- `endSpent` with `Baseline!=head`: correct, it names `B..H`.
- `endSpent` when `TaskHead` errors: correct. It fails before writing the record, so no state is left inconsistent.
- `causeAndWayForward` with `ranNoTest` and `repairedEarlier`: correct and grammatical. It reads "… on an earlier failure, since repaired by its change the landing let through, and the landing gate's last call failed before it ran any test".

**Findings**

1. **MEDIUM · design · `internal/gateslot/runlog.go:644-658` (`leakedOutsideAnyTest`)**
   A package failed outside any test is rerun when any one of its output lines is a leak line, whatever else those lines hold.
   - The board entry asks for a failure "whose only package-level cause is a leaked process", and the diff's own docs say "unless its only failure there is a process its tests left running" (`internal/landingshed/verifygate.go:409`, `internal/landingshed/doc.go:131`).
   - The counter keeps every package-level output line except the status lines (`internal/gatecli/counters.go:446-447`, `:480-488`). So a race report outside any test, a socket finding (`internal/testkit/tmuxkit/tmuxkit.go:171-175`), a git-entry finding (`internal/testkit/tmuxkit/gitentry.go:145-154`) or other TestMain output next to a leak line all qualify for the rerun. A pass is then recorded as a flaky leak.
   - The `TestTierRunFailures` row that puts "stray output" beside the leak line pins this looser reading.
   - Fix: accept the package only when every one of its output lines is a leak line or a known non-failing line, such as the machine-finding line, the remove-directory note, an `exit status N` line or the hidden-count line. Alternatively, reword the docs to say "names a leaked process" and drop "only".
2. **MEDIUM · design · `internal/landingshed/finalize.go:1388-1390` and `internal/landingshed/finalize_batch.go:263-265` (`repairedEarlier = rec.Judged != ""`)**
   On a resume, the halt can claim the attempts went to an earlier, since repaired failure when the fixer has in fact spent turns on the current one.
   - Nothing clears or updates `Judged` when a fixer turn runs. `chargeTurn` only increments `Spent` (`internal/landingshed/fixerrun.go:367-371`). `Judged` is written only by `letThrough` and `rebaseAfterParentMerge` (`internal/landingshed/finalize.go:1533`, `:1450`).
   - The sequence: the fixer repairs failure A and `Judged` is set. The parent merges, `rebaseAfterParentMerge` runs, and the gate fails on B with attempts left. `runFixer` spends the rest on B and halts correctly with `repairedEarlier` false. On `lym loom resume`, `gateAndFix` finds `Spent>=cap` with `Judged` still set and a failing gate, so it halts with "spent every attempt … on an earlier failure, since repaired … and the landing gate fails again". That contradicts the field's own doc, "no fixer turn ran on the failure the gate shows now" (`internal/landingshed/fixerrun.go:101-103`).
   - Fix: derive `repairedEarlier` from state that a later fixer turn invalidates. One option is for `runFixer` or `chargeTurn` to clear `Judged` (or record that a turn was spent after it) when a turn is charged; check first that the other readers of `Judged` (`returningFromFixer`, `rebaseAfterParentMerge`) stay right.
3. **LOW · design · `internal/landingshed/finalize.go:1539-1540` with `:1389`**
   `Judged` is also set when `Baseline==head`, that is, when the fixer ran but committed nothing and the gate then passed on the same head (a flaky pass).
   - A later spent halt then says the earlier failure was "repaired by its change the landing let through", though no fixer change exists.
   - Fix: narrow the wording, for example "since passed", or set `repairedEarlier` only when the let-through range was non-empty.

Tool calls:
1. `internal/gatecli/counters.go` `isStatusLine` and `internal/landingshed/fixerrun.go` `chargeTurn`/`check`, read in one call. My context lacked which package-level lines the counter drops and whether charging a turn touches `Judged`.

No throwaway repositories were created.
