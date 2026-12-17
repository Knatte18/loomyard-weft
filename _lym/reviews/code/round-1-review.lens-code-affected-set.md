```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff forces outside the lines it touches.

**List: per change, the set found**

1. **`tmuxkit.Main` sets `GIT_TRACE2_EVENT` for the whole binary**
   - Wrong: `cmd/testtiming -resources`' git census (finding 1).
   - Covered: `fabricengine/broadrig_test.go`'s `traced` sets the variable per call and restores the earlier value. `gitkit_test.go`'s `TestFixtureGitMarker_ReachesHelperChildren` sets its own through `t.Setenv`. `roleguard_test.go` uses `GIT_TRACE2`, a different variable.
   - Stale: `PATTERN-test-isolation`'s account of `Main` (finding 4).
2. **`tmuxkit.Main` prints a cost line on stdout**
   - Covered: the go-json counter and `testcost.Parse`. The re-exec tests in `gitkit_test.go` only look for a substring or an exit code. `fabriccli`'s exact-output child is intercepted in a package `init`, before `Main`.
   - Wrong: the failure report's package lines (finding 3).
3. **A budget finding can now be a cost finding (`BudgetLine`, `FindBudgetFindings`, `runEnd.budget`)**
   - Covered: `WithoutBudgetLines`, `detachRun.endedBudgetOnly`, `budgetRuns.add` and `budgetRuns.printLine`. All work on the shared prefix.
   - Wrong: the text in `verifytree` and its consumers in `websterengine`, `weaverengine`, `landingshed` and `webstercli` (finding 2).
4. **`RunRecord` gains `package_costs`, `cost_findings` and `cost_notices`**
   - Covered: `lym gate report`. `hubview/gateruns.go` and `cleanupcli` read the records tolerantly and need no change.
5. **New file `package-baselines.json` and its lock in the gate directory**
   - Covered: `SweepRunLog` reads only the `runs` directory. The tent guard lists only the gate directory's `PrebuiltDir` as no-write. `PATTERN-sole-parsers` has its entry.
6. **New config keys**
   - Covered: the template, the guard categories, `templateDefaults`, the refusal rows, `gateslot/doc.go` and `PATTERN-test-speed`.
7. **`runReport`'s signature and the report help page**
   - Covered: its one caller and its test.
   - Wrong: two key definitions were dropped (finding 5).
8. **New verb `lym gate baseline raise`**
   - Covered: `cli.go`, `gatecli/doc.go`, `docs/overview.md` and `PATTERN-test-speed`.
   - Missing: the advice text in finding 2.
9. **Budget renderers moved to `budgetrecord.go`**
   - Covered: same package, so no caller changes. The file-length ratchet entry is removed.
10. **New packages `testcost` and `costkit`**
    - Covered: `docs/overview.md` and the wait-file list in `daemonwakeups_test.go`. `PATTERN-daemon-wakeups`' prose list already omits many listed files, so this is no finding.
11. **PATTERN, stencils and commits**
    - The directive declares no PATTERN change, and the diff changes no stencil.
    - The commits carry no `Pattern-Departure:` trailer, and I found no difference in this lens that needs one.

**Findings**

1. **BLOCKING, design: `internal/testkit/costkit/costkit.go`, `Start`**
   - Summary: `Start` overwrites an inherited `GIT_TRACE2_EVENT`, so `testtiming -resources` silently loses its git census.
   - The census points the child `go test` at a trace directory through that variable, then reads one event file per git process. `Start` now calls `os.Setenv` with its own socket in every test binary. Git started by the tests therefore writes no file there, and `GIT_FIXTURE`, `GIT_CODE` and the subcommand table fall to about zero with no error.
   - I established this by reading the code; I did not run it.
   - Evidence:
     - `cmd/testtiming/census.go:54` sets the variable.
     - `cmd/testtiming/resources.go:201` passes it to the child, and `:258` reads the directory back.
     - `cmd/testtiming/main.go:48-49` documents the census.
     - `costkit.go`'s `os.Setenv(trace2EventEnv, …)` overwrites it.
   - Fix: when the variable is already set on entry, leave it alone and print no cost line, so no zero git count reaches a baseline. Alternatively, have the census use another channel.

2. **MEDIUM, design: `internal/verifytree/verify.go:171` and `:176`**
   - Summary: a cost finding reaches every verify site described as a time overrun, with advice that omits the baseline raise.
   - `BudgetStop` says "only failures are test packages over their time budget". `BudgetAdvice` says to cut the tests, and that the finding "names each package's measured times, budget and slowest tests". A `CostFindingLine` holds none of those, and its other way forward, `lym gate baseline raise`, is never named.
   - Evidence of the same wording downstream:
     - `internal/weaverengine/strand.go:211-212`
     - `internal/websterengine/verifygate.go:534`
     - `internal/webstercli/verify.go:51-53` (help page)
     - `internal/landingshed/finalize_batch.go:566` (log line)
     - `internal/weaverengine/run_test.go:872` asserts "over their time budget"
     - doc comments at `verifytree/verify.go:122,164`, `verifytree/doc.go:20`, `landingshed/handback.go:42`, `landingshed/doc.go:156`, `websterengine/doc.go:290`, `weaverengine/doc.go:58`, `loomshed/verifygate.go:103` and `gatecli/detachfixer.go:109`
   - Fix: reword `BudgetStop` and `BudgetAdvice` to cover both kinds of finding and name the raise verb. Then update the help page, log line, test and comments that repeat the old wording.

3. **LOW, consistency: `internal/gatecli/counters.go:530-554`, `appendKept` and `isStatusLine`**
   - Summary: the cost line is kept as a failed package's own output, so the failure report shows it as a cause.
   - When a binary fails with no failed test, `observePackageOutcome` keeps the package's first output lines. The kit's leftover-process and socket findings are one such case, and they print after the cost line. `isStatusLine` does not know the line, so `lym test cost: {…}` takes one of the capped lines ahead of the real cause.
   - Evidence: `counters.go:514-515` and `:543-554`; `internal/testkit/tmuxkit/tmuxkit.go:171-173`, where `Report` runs before `afterRun`.
   - Fix: have `isStatusLine` also drop a line that opens with `testcost.Prefix`.

4. **LOW, consistency: `pattern/PATTERN-test-isolation.md`, "Private temp directory and leftovers"**
   - Summary: the rule document that describes `Main`'s environment changes and duties does not mention the measurement.
   - It names each variable `Main` sets or clears and what `Main` does after the run. It says nothing of `GIT_TRACE2_EVENT`, the socket in the run directory or the cost line on stdout. A test author who uses git tracing needs the first.
   - Evidence: that section as read in full; `tmuxkit.go:169-171`; the diff's `pattern` piece changes only `PATTERN-sole-parsers` and `PATTERN-test-speed`.
   - Fix: add a bullet there for the three facts.

5. **LOW, consistency: `internal/gatecli/report.go`, `reportCmd`'s `Long`**
   - Summary: commit 10850f111 dropped the help page's only definitions of `partly_carried` and `farm_first_runs`, and the command still prints both keys.
   - The page still says "the partly carried tiers" without defining them, and no longer mentions `farm_first_runs`. The definitions now stand only in Go comments.
   - Evidence: `report.go:344-345` emits the keys; `internal/gatecli/doc.go:914-915` and `report.go:228` hold the remaining definitions.
   - Fix: restore both in shorter form and trim elsewhere to stay under the byte cap.

**Tool calls**

1. `cmd/testtiming/census.go` and every mention of the package budget keys outside the budget files. My context had only grep lines of the census.
2. `PATTERN-leaf-packages`, budget mentions in stencils, the `gate` help page and the report key definitions. None had been read.
3. Verb mentions, gate directory readers and census report docs. These are callers one hop out.
4. `shuttleengine`'s tent paths and `AcquireReadLock`, to check whether a tent can write the new record. Not in context.
5. `resources.go`'s use of `traceEnv`, and `hubview/gateruns.go`. These confirm finding 1 and check a run record reader.
6. `PATTERN-daemon-wakeups` against its test list, and `testtiming/main.go`'s census docs. Neither was in context.

I created no throwaway repository.
