---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/ratchet.go#overruns
    summary: "Baselines are written by finalize alone under the tier number it ran, which in this hub is tier 2 or 4, so the tier 0 and tier 1 runs of every card, batch, webster, darn-write and code-burler-fix call find no baseline and never judge cost."
    fix: "In internal/gatecli/ratchet.go, when a package has no baseline in the run's own tier, judge it against its baseline in the lowest tier whose `Covers` holds that tier. Give `ratchetPolicy` the covering tier numbers from `cfg.Tiers` (`gateslot.Tier.Covers`) in `newRatchetPolicy`, and look the baseline up through them in `overruns` after `baselines.Of(pkg, tier, p.now)` reports none. A covering tier runs at least the covered tier's tests, so its counts are an upper bound: exact for a package with no test of the higher tier, and lenient for any other. Keep `Of`'s answer for a package a stated rise holds open, which is no baseline in any tier. State the bound in the `# Cost ratchet` section of internal/gatecli/doc.go and in pattern/PATTERN-test-speed.md. Add one row to `TestBudgetJudgment`: a tier 0 run judged against a baseline seeded in a tier that covers it."
  - id: F2
    severity: BLOCKING
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/ratchet.go#checkCosts
    summary: "A finalize run that left tests of a package out, through a farm or missing-tool skip or the gate's own watch skip, still lowers that package's least-ever counts, so a later full run of unchanged code fails with a cost finding."
    fix: "In `checkCosts`, fold only runs that ran the whole package. Leave out of the costs handed to `gateslot.RecordMeasurements` every package named by a `toolSkip.pkg` of `result.toolSkips`, which is still filled when the farm path calls `checkBudget` ahead of `runSkippedHere`. Fold nothing from a run whose gate-added skip names more than the held tests, that is when `len(run.skip) > len(run.held)`, since `planTierRuns` sets `run.skip` to the union of the watched and the held names. Judging such a run stays right, because a partial run only costs less. State the bound in internal/gatecli/doc.go: a package with a test that always skips on the host gets no baseline from it. Add a `TestBudgetJudgment` row of a finalize run with a tool skip whose lower cost leaves the baseline as it was."
  - id: F3
    severity: BLOCKING
    class: design
    origin: "lens:code-correctness"
    location: internal/testkit/costkit/costkit.go#sampleSleep
    summary: "Sleep is sampled once a second in whole seconds per goroutine and held to the least value ever seen plus the larger of 20% and 1 s, so chance alone fails an unchanged package, and no second run confirms a cost finding."
    fix: "Make the sleep check outlast its sampling error, in three places. (1) In internal/gatecli/ratchet.go, replace the flat 1 s floor of `sleep seconds` with an error term that grows with the baseline, such as `3*sqrt(base+1)` seconds. (2) In `RecordMeasurements` of internal/gateslot/baseline.go, lower `SleepSeconds` only when the measured value is below the baseline by more than that same term, so the baseline no longer drifts to the luckiest run; share the term from one function in gateslot. (3) In `checkCosts`, run a touched package past its baseline once more through the `budgetRerunner` that `checkBudget` already receives, narrowed by `narrowToPackages`, and make it a finding only for measures that are past their allowance in both runs; pass the rerunner into `checkCosts`. Unverified: that the term covers sleeps correlated across parallel tests, which the re-run is there to catch. Update the floor text in internal/gatecli/doc.go, pattern/PATTERN-test-speed.md and _lym/landing/summary.md, and add a `TestBudgetJudgment` row where the re-run comes in within the baseline."
  - id: F4
    severity: BLOCKING
    class: design
    origin: "lens:code-correctness"
    location: internal/gateslot/baseline.go#RecordMeasurements
    summary: "Baselines are lowered, and a stated rise is ended, by each passing tier run of a finalize call before the call has passed and before the task has landed, so a task that cuts tests and never lands fails its siblings, and a sibling still on the old code can undo a rise its task already stated."
    fix: "Separate measuring from settling. In internal/gatecli, collect the costs per tier and host on the `execution` instead of calling `RecordMeasurements` in `checkCosts`, and after the lint steps of `runTest`, when the call is a finalize call with `failed.code == 0`, write them to the baseline record as the slug's pending measurement. Add a gateslot function that folds a slug's pending measurement into the baselines, and ends its rise, and call it where the run's landing is recorded: `(fz *Finalize) recordLanding` in internal/landingshed/finalize.go, which every landing path calls. Make that call ahead of its early return for nil dependencies. Drop a pending measurement older than `BaselineRaiseHold`. Unverified: how landingshed is handed the hub's gate directory, so add it as a dependency beside `Deps.RecordLanding`; and that a queue batch, whose leader gates the whole chain, settles the rises of its other members, so fold the leader's measurement for every slug of the landed prefix. Correct the sentences on when a baseline is set in the raise help, internal/gatecli/doc.go, internal/gateslot/doc.go, pattern/PATTERN-test-speed.md and _lym/landing/summary.md. Extend `TestPackageBaselines` with a pending measurement that changes no baseline until it is settled."
  - id: F5
    severity: BLOCKING
    class: design
    origin: "lens:code-affected-set"
    location: internal/testkit/costkit/costkit.go#Start
    summary: "`Start` overwrites an inherited GIT_TRACE2_EVENT, so `go run ./cmd/testtiming -resources` now reports zero git processes for every package that runs through tmuxkit.Main."
    fix: "In `Start`, when GIT_TRACE2_EVENT is already set and not empty, leave it as it is and open no socket. Have `Report` then print no cost line, so a binary whose git calls went elsewhere reports no false zero. A test binary re-executed as a helper then also sends its git events to its parent's socket, where they count. Say so in the package doc of internal/testkit/costkit/costkit.go, and have `end` unset the variable only when `Start` set it, which its `m.trace != nil` check already does. Check it with `go run ./cmd/testtiming -resources -pkg ./internal/gitkit -tags tier1`, whose git table must list git processes again."
  - id: F6
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/testkit/costkit/cpu_unix.go#cpuSeconds
    summary: "CPU time includes `go build` children a test waits for, so a package such as cmd/lym is judged partly on the state of the Go build cache and not on its tests."
    fix: "Add to costkit an exported function that takes the `*os.ProcessState` of a finished build and adds its user and system time to a discount, and have `Snapshot` subtract the discount from `cpuSeconds`. Call it after the build in `TestCrossCompileLinux` (cmd/lym/crosscompile_test.go), in the `go build` of internal/farmserve/runner_integration_linux_test.go, and in `compile` of internal/testkit/lymbin/lymbin.go. `ProcessState` covers the build's own waited children, as RUSAGE_CHILDREN does. Name the discount in the costkit package doc. Unverified: how much the build's CPU time varies between runs, since the tier's own vet and test compile much of the tree first."
  - id: F7
    severity: MEDIUM
    class: design
    origin: "lens:code-affected-set"
    location: internal/verifytree/verify.go#BudgetAdvice
    summary: "Every verify site reports a cost finding as a package over its time budget and advises only cutting tests, never naming lym gate baseline raise."
    fix: "Reword `BudgetStop` to `only failures are test packages over their time budget or their cost baseline: <packages>`. Reword `BudgetAdvice` to say that each package's budget finding line in the output names what rose, that its tests are cut to a few broad ones under PATTERN-test-speed, and that a cost the change must raise is stated with `lym gate baseline raise <package> --reason <why>`. Keep the words `cut each named package's tests`, which tests in internal/loomshed and internal/landingshed assert. Update the expected `over their time budget: <package>` strings in internal/loomshed/verifygate_test.go, internal/websterengine/verifygate_test.go, internal/landingshed/verifygate_test.go, internal/landingshed/fixerrun_test.go and internal/weaverengine/run_test.go. Say the same in the `lym webster verify` help (internal/webstercli/verify.go), the log lines in internal/landingshed/finalize_batch.go and internal/websterengine/verifygate.go, and the doc comments a search for `over their time budget` finds."
  - id: F8
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/ratchet.go#newRatchetPolicy
    summary: "Words after `--` that multiply or cut a run's cost without filtering tests, such as -count=5, -race or -short, leave the ratchet on, so such a call fails an unchanged touched package or lowers its baseline."
    fix: "In `newRatchetPolicy`, also turn the ratchet off when `request.args` holds a flag that changes a run's cost: `count`, `race`, `short`, `cpu`, `cover` or `msan`, read through `testFlagName`. Keep it on for `-count=1`, which only turns the test cache off. Keep these names in a list of their own beside `filterFlags` in internal/gatecli/emptytier.go, since `isFilterFlag` also decides other checks. Extend the sentence on words after `--` in internal/gatecli/doc.go's `# Cost ratchet` section."
  - id: F9
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/gateslot/baseline.go#RaiseBaselines
    summary: "A second task's raise of a package silently replaces a live raise of another task, whose own finalize call then no longer sets the baseline it stated."
    fix: "Keep one live rise per task. Make `PackageBaseline.Raise` a list of `BaselineRaise`, and have `RaiseBaselines` replace only the entry of the same slug. `Holds` then reports whether any entry is live, and `RecordMeasurements` ends only the caller's entry and leaves the package open while another task's entry is live. Update `packageCostRow` and its rendering in internal/gatecli/report.go, the two tests that build a `Raise`, and the raise help. Extend `TestPackageBaselines` with a second task's raise over a live one."
  - id: F10
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: internal/gateslot/baseline.go#RecordMeasurements
    summary: "The entry asks for a stated step the run records, but the rise's task and reason are erased when the rise takes effect, and no run record carries them, so nothing afterwards says who raised a baseline or why."
    fix: "Keep the rise that set a baseline. Add an optional `raised_by` field of type `*BaselineRaise` to `TierBaseline`, set it in `RecordMeasurements` when the caller's own rise is ended, and keep it when a later measurement lowers the baseline. `lym gate report` then shows it through the `baseline` it already prints. Name the field in the report help and in internal/gateslot/doc.go, and assert it in the step of `TestPackageBaselines` where the raising task sets the baseline again."
  - id: F11
    severity: MEDIUM
    class: decision
    origin: "lens:code-scope"
    location: internal/testkit/costkit/costkit.go:11
    summary: "The entry asks to count processes started and time in waits on a deadline or poll, but a non-git process that a test or the code under test starts itself and every timer wait in a select or channel receive go uncounted, and only the change description records the gap."
    fix: "Leave the code in place and defer this to the run's parent, since the fixer cannot widen or narrow the entry. The choices are two. Accept the gap, so the counts cover git, the kits' own processes, tmux servers and time.Sleep, with CPU time as the only measure of the rest. Or build what is missing: a counted start in internal/testkit for the test files that call exec.Command directly, about 210 lines by a search that leaves out git and tmux, and a counted wait helper for the polls. A process that production code starts stays out of reach of a test kit under either choice."
  - id: F12
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/testkit/costkit/costkit.go#Report
    summary: "When the trace socket does not open, the line still reports git_calls 0 as a measurement, and one such finalize run sets a zero baseline that fails every later run until a raise."
    fix: "Off Windows, have `Report` print no cost line when `Start` could not open the socket, so the package counts as unmeasured and is judged by its time budget alone. Use the same condition the fix of F5 adds for an inherited trace target. Keep the line on stderr that names the cause."
  - id: F13
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/baselineraise.go#runBaselineRaise
    summary: "The raise reports success for a name that is no package, such as ./internal/gatecli, whose real baseline then stays, and for a worktree whose origin record did not read, whose rise then belongs to no task."
    fix: "In `runBaselineRaise`, refuse a package argument that opens with `.` or `/`, with a way forward that says to name the import path as the finding line prints it. Read the origin record there with `fabricengine.ReadOrigin` and refuse on its error, instead of taking the empty slug `originSlug` returns after logging it. Keep the empty slug for a worktree with no origin record, such as the prime."
  - id: F14
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/report.go#runReportVerb
    summary: "A malformed baseline record fails the whole report with the way forward to re-run the same command, which cannot mend it."
    fix: "In `runReportVerb`, when `gateslot.ReadBaselines` fails with `state.ErrDecode`, log a warning that names the file and go on with an empty record, so the rest of the report prints and the next finalize call or raise replaces the file. Keep the refusal for any other read error."
  - id: F15
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/gatecli/report.go#reportCmd
    summary: "The help trim in 10850f111 removed the only help text that defines partly_carried and farm_first_runs, and the report still prints both keys."
    fix: "Restore both definitions in `reportCmd`'s `Long`, shortened, for example `partly_carried counts the tiers that ran only what no earlier pass covered, outside tier_runs; farm_first_runs the runs farm-first sent to a free farm slot unweighed.` Stay within the 2000 bytes `maxLongBytes` in cmd/lym/clitree_test.go allows by shortening other sentences, such as the new package_costs line and the abandoned-runs line, without dropping another key's definition."
  - id: F16
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/gatecli/counters.go#isStatusLine
    summary: "The cost line is kept among a failed package's own output lines, ahead of tmuxkit's leftover and socket findings, so the failure report shows it as a cause."
    fix: "In `isStatusLine`, also return true for a line that opens with `testcost.Prefix`, and add the cost line to its doc comment's list. The file already imports internal/testcost, and `observeBudget` parses the line from the event itself, so the measurement is not affected."
  - id: F17
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-test-isolation.md
    summary: "The rule document that lists what tmuxkit.Main sets in the environment and does after the run leaves out GIT_TRACE2_EVENT, the trace socket and the cost line on stdout."
    fix: "In the section `Private temp directory and leftovers`, add a bullet: `Main` points `GIT_TRACE2_EVENT` at a datagram socket in the run directory for the length of the run, a test that sets the variable itself takes its own git calls out of the count, and `Main` prints the package's cost line on stdout before its sweep. Match it to the behaviour the fix of F5 leaves for an inherited value."
---

The diff builds the parts the board entry names: a cost line, a kit, a baseline record, a ratchet, a raise verb and report rows.
Its arithmetic and its record handling are sound.
The verdict is BLOCKING because of when baselines are set and what they are compared with.
Most gates never judge cost, and the ones that do can fail code that did not change.

Three checks ran on the branch's code:

- `lym gate test --tier 1` from a build of this branch, over five packages, three times.
  Git and process counts held within one call (`internal/gitexec` 213, 213, 214; `internal/gitkit` 70 each time), so those two counts are steady.
  `internal/gitkit` with `-count=2` read 135 git calls against 70.
- `go run ./cmd/testtiming -resources -pkg ./internal/gitkit -tags tier1` reported 0 git processes.
- A simulation of the one-second sampler: 100 sleeps of 50 ms at random over 20 s, judged against the least of five earlier runs.
  The unchanged package failed in 61% of 2000 trials.

### [BLOCKING] Most gates have no baseline to judge against

**Location:** `internal/gatecli/ratchet.go#overruns`

**Issue:** The hub's `finalize` key lists tiers 0, 1, 2 and 4, and tier 2 covers 0 and 1.
`dropCovered` therefore leaves tiers 2 and 4, and the hub's recent finalize records show only those two.
Only finalize writes baselines, keyed by `run.number`.
`darn-write`, `code-burler-fix`, `webster`, `batch` and `card` run as tier 0 or 1, where `Of` finds nothing.
A rise so fails first at landing, or at `adopt`, though the entry says a gate call fails when a touched package rises.

### [BLOCKING] Partial runs lower the baseline

**Location:** `internal/gatecli/ratchet.go#checkCosts`

**Issue:** `checkCosts` folds every costed package of a passing finalize run.
On the farm, `farmkit.SkipInsideFarmRun` skips tests in `internal/farmserve` and `internal/gatecli`, and `checkBudget` folds the run before `runSkippedHere` runs them on this machine.
A missing program skips tests the same way, and a change ranked low risk narrows finalize with a gate-added `-skip` that `newRatchetPolicy` does not see.
Counts are shared across machines and keep their least value, so one partial run makes the next full run a rise.

### [BLOCKING] The sleep figure fails unchanged packages by chance

**Location:** `internal/testkit/costkit/costkit.go#sampleSleep`

**Issue:** Each sample adds a whole second per sleeping goroutine, so many short sleeps give a figure with a wide spread.
The baseline keeps the least figure ever seen, and the allowance above it is the larger of 20% and 1 s.
Polls with `time.Sleep` also sleep longer on a slower or loaded machine, while this figure is shared across machines.
A time budget finding is confirmed by a re-run, and a cost finding is not.

### [BLOCKING] Baselines settle before the work lands

**Location:** `internal/gateslot/baseline.go#RecordMeasurements`

**Issue:** The fold runs per tier run, so a finalize call that passes tier 2 and then fails tier 4 or a lint has already lowered the baselines and ended the rise.
A call that passes may still never land.
The change description gives as its reason for finalize-only lowering that a task deleting a slow test would otherwise fail its siblings; an unlanded finalize pass still does that.
In the other direction, once a rise has ended, a sibling finalizing on the old code lowers the baseline back, and the next task to touch the package fails.

### [BLOCKING] The git census of testtiming reads zero

**Location:** `internal/testkit/costkit/costkit.go#Start`

**Issue:** `cmd/testtiming/census.go` hands `go test` a trace directory through `GIT_TRACE2_EVENT` and counts the event files in it.
`Start` replaces the variable with its own socket in every test binary.
The run above over `internal/gitkit`, which makes 70 git calls by the kit's own count, reported none, with no error.

### [MEDIUM] CPU time includes in-test builds

**Location:** `internal/testkit/costkit/cpu_unix.go#cpuSeconds`

**Issue:** `TestCrossCompileLinux` runs `go build ./...` and waits for it, so its CPU time joins `cmd/lym`'s figure.
How much the build compiles depends on the build cache, and the least value ever seen is the baseline.
The correctness lens filed this as BLOCKING.
It is MEDIUM here because the tier's own vet and test compile much of the same tree first, and no run measured the spread.

### [MEDIUM] Verify sites word a cost finding as a time overrun

**Location:** `internal/verifytree/verify.go#BudgetAdvice`

**Issue:** `FindBudgetFindings` now also finds lines for cost findings, and `BudgetStop` and `BudgetAdvice` still speak of the time budget, measured times and slowest tests.
An agent or orch that reads the halt is told only to cut tests, and never learns of the raise verb that the entry makes the one way up.

### [MEDIUM] Cost-changing words after `--` leave the ratchet on

**Location:** `internal/gatecli/ratchet.go#newRatchetPolicy`

**Issue:** `isFilterFlag` knows `run`, `skip`, `list` and `bench` only.
A hand call with `-count=5` multiplies the counts and fails a touched package, as the measured doubling with `-count=2` shows.

### [MEDIUM] A second raise drops the first

**Location:** `internal/gateslot/baseline.go#RaiseBaselines`

**Issue:** The record holds one rise per package, and a raise overwrites it whatever task stated it.
The first task's measurement is then skipped as another task's, and the second task's code, which may lack the first's tests, sets the baseline.

### [MEDIUM] The stated rise leaves no record

**Location:** `internal/gateslot/baseline.go#RecordMeasurements`

**Issue:** `entry.Raise = nil` drops the task and the reason at the moment the higher baseline is set.
`RunRecord` has no field for a rise, so the entry's "a stated step the run records, never silently" holds only until the rise takes effect.

### [MEDIUM] Two asked-for measures are counted in part

**Location:** `internal/testkit/costkit/costkit.go:11`

**Issue:** The kit's doc names both gaps, and the change description repeats them, but no added entry of the record accepts them.
In the runs above, `internal/proc` and `internal/verifyrun`, whose tests start processes, both read 0 processes.

### [LOW] A failed trace socket records zero git calls

**Location:** `internal/testkit/costkit/costkit.go#Report`

**Issue:** `Start` says on stderr that git calls go uncounted, and `Report` still prints `git_calls: 0`.
`lowerCounts` takes that as the least value.

### [LOW] The raise accepts names it cannot act on

**Location:** `internal/gatecli/baselineraise.go#runBaselineRaise`

**Issue:** A path in place of an import path is stored as a key of its own and answered with ok.
`originSlug` logs a failed read and returns an empty slug, so the rise is stored for no task.

### [LOW] A malformed baseline record blocks the report

**Location:** `internal/gatecli/report.go#runReportVerb`

**Issue:** The writers replace a malformed record, and the report refuses on it.
Its way forward, to re-run the same command, meets the same file.

### [LOW] The help no longer defines two printed keys

**Location:** `internal/gatecli/report.go#reportCmd`

**Issue:** `partly_carried` and `farm_first_runs` are still printed, and their definitions now stand only in Go comments.
The byte cap that forced a trim is real: `maxLongBytes` is 2000.

### [LOW] The cost line shows as a failure cause

**Location:** `internal/gatecli/counters.go#isStatusLine`

**Issue:** `Main` prints the cost line before `afterRun` reports leftovers and sockets.
When such a finding fails a package with no failed test, the cost line takes one of the report's capped lines ahead of the cause.

### [LOW] PATTERN-test-isolation does not describe the measurement

**Location:** `pattern/PATTERN-test-isolation.md`

**Issue:** The section lists each variable `Main` sets and each thing it does after the run.
A test author who traces git needs to know that `Main` now owns `GIT_TRACE2_EVENT`.

## Rejected

- Hard-coded floors add an allowance the entry does not ask for (lens code-scope): the floors keep small counts from failing on noise, are named in the template, and the measured one-call spread of `internal/gitexec` shows the need; F3 covers the one floor that is too small.
- `package_budget_exempt` still stands (raised by the focus file's scope question): the entry removes it only once the ratchet holds every package, which needs finalize runs after this lands.
- Baseline rows in `lym gate report` ignore `--slug`: a baseline belongs to the hub and not to a slug, and the test states that.
- A re-executed test binary's cost line overwrites its parent's: the parent prints last, and the counter keeps the last line before the package closes.
