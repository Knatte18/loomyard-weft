---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/scopes_integration_test.go#TestGateTest_DotnetBuildStep
    summary: The dropped no-test-class step was the only live test of a build-only run (a shared build with no tier invocation, run in tier0's slots, its exit failing the call); the tests named as covering it plan that run or drive a Go-scoper build with test targets, so the goal's repeat-coverage licence does not hold for this drop.
    fix: "Restore the step \"a dotnet scope that selected no test class runs the build once in tier0's slots, runs no tier0 command and runs tier1 whole\" as the first f.step of TestGateTest_DotnetBuildStep in internal/gatecli/scopes_integration_test.go, as it stood at 56809e88 (git show 56809e88:internal/gatecli/scopes_integration_test.go), and restore the doc comment's first line \"TestGateTest_DotnetBuildStep runs the shared build of a dotnet scope in tier0's slots and fails the call with its exit.\" In _lym/landing/summary.md, remove the dropped-steps bullet for this step and change \"Five flow-test steps\" to \"Four flow-test steps\". Unverified: that a narrower step holding only the build-only assertions (one build record in the pool's slot, tier0's empty-pass run record, exit 3 under helperBuildExitEnv=3) would cost less; the restored step is the safe fix."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/test_integration_test.go#eventually
    summary: Several waits on a file still poll eventually on its 10 ms sleep, though a file event shows each change; this goes against the goal's "a test that waits on a timer waits on the event instead", and against the new doc line on eventually and the change description, which both say eventually stays only for states no file change shows.
    fix: "In internal/gatecli, move three waits from eventually to eventuallyAt on the file each one reads: (1) runningGate.standIn in test_integration_test.go, on the stand-in's record file, the path the gate run passes in helperRecordEnv (read how tierRecords finds it and pass that path); (2) the \"the gate's wait record\" wait in test_integration_test.go, as a call of awaitChange(f.waitDir, nil, eventualBound, <the same condition>) that fails the test with \"timed out waiting for the gate's wait record\" when it returns false; fswatch.Watch delivers every entry's change when names is empty; (3) \"the call's fresh run\" in detachfront_integration_test.go, on filepath.Join(<the key dir rig.currentRun reads>, currentFile). Leave the waits on a process's end, on the slot pool's locks, on an in-memory buffer (farm_integration_linux_test.go's proof line and farmrun_integration_linux_test.go's pair output) and on heavytree's mutex on eventually. Then reword eventually's new doc line to \"It suits a state no file change shows, such as a process's end, a released lock or an in-memory buffer.\" and the change description's eventually bullet to match. Unverified: the exact record-file path standIn reads, which the fixer reads from tierRecords before editing."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:19
    summary: "The sleep-seconds figure is costkit's sample of goroutines in time.Sleep (costkit.go sleepingGoroutine \" [sleep\"); the new waits block in select on a file event or the 1 s backstop ticker, which the sampler does not count, so the reported fall from 30 to 4-5 s also drops waits the backstop still ends on a timer, and the description does not say so."
    fix: "In _lym/landing/summary.md's ## Result section, after the sentence \"The sleep falls by about 85 %, and git calls and processes by about 2 % each.\", add: \"The sleep figure samples goroutines in `time.Sleep` only. A wait now blocks in `select` on a file event or on a one-second backstop tick, and neither counts as sleep. A wait whose change no file event shows, such as a listener's liveness after its exit, still ends on the backstop timer, uncounted.\" Make no change to the figures."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:33
    summary: "The description says waitFarmStatus runs `lym gate status` again only when the state record or socket changes, but awaitChange also reruns it on every one-second backstop tick, so a status wait with no change still starts one process a second; the doc of waitFarmStatus names only the file changes."
    fix: "In _lym/landing/summary.md replace \"`waitFarmStatus` takes the listener's paths and runs `lym gate status` again only when the state record or socket changes. It no longer starts one every 250 ms.\" with \"`waitFarmStatus` takes the listener's paths and runs `lym gate status` again on each change to the state record or socket, and once a second with no change, where it ran one every 250 ms.\" In internal/gatecli/farm_integration_linux_test.go, change waitFarmStatus's second doc line to \"It runs the status again on each change to the state record or the socket of the listener at paths, and once a second with no change.\""
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/test_integration_test.go#awaitChange
    summary: "When fswatch cannot watch the directory (EACCES, an exhausted inotify limit), watchNearest returns nil and awaitChange waits only on the 1 s backstop, silently; fswatch's doc says the caller falls back to its poll cadence, which was 10 ms, and FrontLifeCycle's edited-plan step races a runner started 300 ms late, which a 1 s wake loses."
    fix: "In awaitChange in internal/gatecli/test_integration_test.go, when watcher is nil after watchNearest, wait on time.After(10 * time.Millisecond) in place of changes in that iteration's select, as a fallback poll at eventually's cadence; keep the backstop ticker and the expired case unchanged. Name the fallback in awaitChange's doc: \"While no watch can be set, it reads holds every 10 ms.\""
---

## Holistic review

The diff is test-only and matches the goal's main thrust: file-event waits through `internal/fswatch` replace most sleep loops, and four of the five dropped steps have their behaviour asserted elsewhere.

- The SIGTERM-to-the-runner and passed-lease steps: `TestGateRunner`'s two subtests (`test_integration_test.go:2006` and `:2035`) assert the exit file, the ended tier tree and the free slot on a live runner. `TestJoinable`'s `EndedRunWithTheMark` row asserts that an ended, abandoned run is not joined. Not a defect.
- The runner-that-never-starts step: `TestFrontStartRun`'s rows assert the failed call, its `--wait` and rerun lines, the passed lease and the front's claim. `TestGateRunner_Refusals`' `PassedLease` row asserts the `no live lease` refusal. Not a defect.
- The hub-and-machine env file step: `envconfig`'s `config_test.go` rows assert the machine-over-hub layering. LiveFlowsOverOneHub's shared-build env step asserts the hub env file reaching a live tier inside a hub. Not a defect.
- The dotnet no-test-class step: this one is not covered elsewhere (F1).

No step that remains relied on state a dropped step left behind.
The env step's cleanup removed its own files.
FrontLifeCycle's later steps start their own calls.
Every helper the dropped steps used keeps another caller, and the `none` launch mode, `helperRoleEnded`, `runnerNeverStartedLine`, `abandonGrace` and `requireFailedStart` are gone with no reference left.

Each `waitFarmStatus` condition reads fields that change with the state record or the socket:
- holders, queue and farms come from the state record, which the listener rewrites on each queue report;
- `Live` turns true only after the lock is held and the record written.

A listener's exit shows through the socket's removal, or else on the backstop.
`awaitChange` loses no event: it sets the watch before each read of `holds`, and fswatch closes its channel only on the caller's own Close, so a closed channel is never selected and the loop cannot spin.

No commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
The directive declares no PATTERN change, and the diff makes none.
The change description names no tooling.
Its `two-way` door and `tests` blast radius fit a test-only diff.

### [MEDIUM] The dotnet build-only run lost its only live test

**Location:** `internal/gatecli/scopes_integration_test.go#TestGateTest_DotnetBuildStep`

**Issue:** The dropped step drove the one live run of a shared_build tier whose share selected no test class.
In that run the build runs alone in tier0's slots, with no tier invocation (`run.go:665`, `run.go:697`), and a failing build fails the call.
The LiveFlowsOverOneHub shared-build step runs a Go-scoper call with test targets, so it never reaches that branch.
`TestPlanTierRuns`' dotnet row only plans `tier0 computed none buildonly` and runs nothing.
The steps left in `TestGateTest_DotnetBuildStep` cover an inert or empty diff, which runs no build, and a carry: false whole command, which is not build-only.
The goal licenses a drop only where coverage repeats, so this drop is out of scope.

### [MEDIUM] File waits left on eventually's sleep loop

**Location:** `internal/gatecli/test_integration_test.go#eventually`

**Issue:** `standIn` waits on the stand-in's record file.
The "gate's wait record" wait reads `f.waitDir`.
"The call's fresh run" waits on the key's current file.
Each still polls on eventually's 10 ms `time.Sleep`, though a file event shows its change.
The new doc line on `eventually` and the change description say it stays only for states no file change shows.
The goal puts the sleep first, so these waits belong on the event too.

### [MEDIUM] The sleep figure does not say what it stops counting

**Location:** `_lym/landing/summary.md:19`

**Issue:** costkit's sleep counter samples goroutines whose stack reads ` [sleep`, which is `time.Sleep` only.
The new waits block in `select`.
So waiting that a file event ends, and waiting the one-second backstop ticker ends, both leave the counter.
The backstop carries any wait whose change no file event shows, such as a listener's liveness after a killed listener left its socket.
Some of the reported fall is therefore timer waiting the counter no longer sees, not less waiting.
The description presents the fall without naming that.

### [LOW] The status wait still runs a process every second

**Location:** `_lym/landing/summary.md:33`

**Issue:** `awaitChange` reruns `holds` on every backstop tick.
So `waitFarmStatus` starts a `lym gate status` process once a second while nothing changes.
The description says it runs one only on a change.
The function's doc names only the file changes.

### [LOW] A failed watch silently waits on the one-second backstop

**Location:** `internal/gatecli/test_integration_test.go#awaitChange`

**Issue:** `watchNearest` returns nil on a watch failure other than absence.
`awaitChange` then selects only on the backstop and the bound, which turns a 10 ms poll into a 1 s one with no sign of it.
Commit 5797d03 states that a read one second late breaks FrontLifeCycle's edited-plan step, which races a runner launched 300 ms late.

## Rejected

- Commit f93d7eb names `TestPlan` for `TestPlanTierRuns` (code-affected-set F3, NIT): the change description already discloses it, and amending a pushed commit is refused, so the review range offers no fix.
- The same set of leftover `eventually` waits as a LOW consistency finding (code-affected-set F1): merged into F2. The proof-line and pair-output waits it lists read in-memory buffers, not only files, so F2 leaves them on `eventually`.
- The "run directory is gone" wait (`farmrun_integration_linux_test.go:1120`), listed by both the code-scope and code-affected-set lenses: it globs across every peer directory, so no single watched directory shows its change. It stays on `eventually`.

## Focus departures

- "Check the claim that the remaining git calls sit in steps that are each the only live test of what they assert, and that no heavy test could be merged, dropped or moved to a later tier as the goal and PATTERN-test-speed ask." I checked the five dropped steps and the steps around them. I did not re-run the git census or audit every remaining flow step of the package against the rest of the suite, since that census is a whole-package run outside this review's read-only reach. The claim stays the writer's, checked only as far as F1 shows it fails for one dropped step.
