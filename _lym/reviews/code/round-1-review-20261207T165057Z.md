---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/build.go:137
    summary: A crashed first build prints its failing build summary line even when the rerun passes, so gateslot.FailedTier blames the build for a later tier's test failure, and landingshed writes a landing failure record with Build true and no failing tests
    fix: "Move the printLine(e.request.stderr, gateslot.BuildSummaryLine(record, logPath)) call out of runBuildOnce into runBuild. Have runBuildOnce return the record beside the attempt, and have runBuild print the summary line once: for the rerun when one ran, and otherwise for the first attempt, including when the ctx is cancelled during the rerun delay. The first attempt's record is still written by writeRecord, as retryTier's recordFirst does for a tier. In the new step of TestGateTest_LiveFlowsOverOneHub (internal/gatecli/test_integration_test.go:1063), assert that stdout holds exactly one line opening `gate test: build before tier0 wall` and that it reads `exit 0`. Unverified: that the step fails once the first summary line is printed again."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/build.go:103
    summary: The build's exit is read through exitCodeOf, which maps a shell that died of a signal to 1, so a build whose shell execs a crashing last command is never rerun, while the tier rerun reads the same case as 128 plus the signal
    fix: "In runBuildOnce, replace `exit := exitCodeOf(runErr)` with `exit := gaterun.TierExitCode(runErr)`. TierExitCode is exported from internal/gaterun, which build.go already imports, and it differs from exitCodeOf only by mapping a process a CrashSignals signal ended to 128 plus the signal. The shell runs `sh -c` with coreDumpsOffPrelude before the command (internal/gaterun/child_unix.go:33-35). Unverified: whether the platform shell execs the last command of that string."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/build.go:60
    summary: A rerun refused at start returns the refusal with e.buildDone still true from the crashed first attempt and buildFailure empty, against the doc comment's promise that a refused build stays undone; in the budget re-run path the call goes on and later opted-in tiers run on an unbuilt tree
    fix: "In runBuild's rerun branch, set `e.buildDone = false` before `return tierResult{refusal: attempt.refusal}, false` at build.go:60-61, so the next opted-in tier runs the build again, as the doc comment at build.go:38-39 states."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:96
    summary: "The package doc still says \"The build step is not rerun.\", which the diff makes false"
    fix: "Replace `// The build step is not rerun.` at internal/gatecli/doc.go:96 with a line saying the build step gets one rerun of its own when a crash signal ends it, as the build section below describes."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/test_integration_test.go:1063
    summary: No test drives a shared build that crashes in both its first run and its rerun, so a break that lets the opted-in tiers run after a second crash, or that lets the first attempt's result decide, goes uncaught
    fix: "Let the stand-in's crash mode crash every shared build, for example a second value of helperBuildCrashOnceEnv's mode or a sibling env constant, and add assertions in TestGateTest_LiveFlowsOverOneHub, in the new step or a sibling step: the gate exits 134, buildRecords holds two records, no tier invocation ran, and the tier's record has blocked_by the rerun's log."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/build.go:44
    summary: The production rerun of every crashed shared build, on every hub and opted-in tier, goes beyond the Goal, which asks only that the test tell a crashed toolchain apart from a wrong red-first verdict
    fix: "Leave the code in place and defer to the run's parent, who picks one of two: rule the shared-build rerun in scope, or revert it, that is runBuild's rerun branch, buildAttempt's rerun use, the Rerun mark, the build.go header and doc.go lines that describe it and the live-flow step with its stand-in mode, keeping crashSignalOf, the noTestRanReason change and the integration-test check."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1214
    summary: docs/overview.md and docs/dotnet-hub.md:68 still say the hub's build runs once per call on this machine, with no word of the crash rerun
    fix: "In docs/overview.md:1214 and docs/dotnet-hub.md:68, add after `runs once per call` that a build a crash signal ended runs once more."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/runlog.go:150
    summary: The Rerun field's doc names only a tier's rerun after a runner crash, a shortage or a memory stop, while build records now carry it after a build crash
    fix: "Extend the RunRecord.Rerun doc comment at internal/gateslot/runlog.go:150-153 to say it is also set on the shared build's one rerun after a crash signal ended its first run."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:5
    summary: The change description's case that the crash is the host's rests on a passing re-run of the test and farm occurrences of the abort, which nothing on the branch shows
    fix: "In _lym/landing/summary.md, name the run log or run record path of the passing re-run and of one farm occurrence, or reword the paragraph to say the crash was seen once and the same tree passed later, with no claim beyond that."
---

### [BLOCKING] A recovered build crash leaves a failing build summary line that FailedTier reads as the call's failure

**Location:** internal/gatecli/build.go:137

**Issue:** `runBuildOnce` prints `gateslot.BuildSummaryLine` for every attempt, so a call whose build crashed and then passed prints `gate test: build before tier0 … exit 134 …` and then an exit-0 line.
`gateslot.FailedTier` (internal/gateslot/runlog.go:999-1023) returns the first summary line with a non-zero exit.
When a tier then fails on its tests, `landingshed`'s `writeFailure` (internal/landingshed/verifygate.go:124-127) records `Build: true` and skips the failing tests, and the pr-review reason (verifygate.go:584-587) says the build failed.
The tier rerun avoids this: `retryTier`'s first attempt is written by `writeRecord` alone, with no summary line.
A misattributed landing failure record sends a fixer after a build that passed.

### [MEDIUM] The build's exit misses a crash that ends the shell itself

**Location:** internal/gatecli/build.go:103

**Issue:** `exitCodeOf` (internal/gatecli/run.go:957-969) returns 1 for an `ExitError` whose code is -1, which is the case when the shell process itself is signalled, as when it execs the last command of its `-c` string.
`crashSignalOf(1)` is empty, so no rerun runs, and red-first's reason does not name the crash.
`gaterun.TierExitCode` reads the same case as 128 plus the signal, so the build's rerun condition is narrower than the tier's.
The reported incident read exit 134, so a shell waited there; a hub whose build command is one simple command misses the rerun.

### [MEDIUM] A refused rerun leaves the build marked done

**Location:** internal/gatecli/build.go:60

**Issue:** the first attempt sets `e.buildDone` (build.go:111).
When the rerun is refused, `runBuild` returns the refusal with `buildDone` true and `buildFailure` empty.
`buildPlan` then answers neither run nor blocked for the next opted-in tier.
The local path halts on a refusal, but `rerunOnLocalSlots` (internal/gatecli/farmroute.go:474-479) turns it into a cause and the call goes on.
The doc comment at build.go:38-39 states the build stays undone on a refusal.

### [MEDIUM] The package doc still says the build is not rerun

**Location:** internal/gatecli/doc.go:96

**Issue:** the rerun paragraph ends `The build step is not rerun.`, while the build section at doc.go:289-290, added by the diff, says a crashed build runs once more.

### [MEDIUM] No test drives a build that crashes twice

**Location:** internal/gatecli/test_integration_test.go:1063

**Issue:** the stand-in crashes only once, because it creates its marker on the first run (test_integration_test.go:356-364).
Nothing checks that a second crash still fails the call and blocks the opted-in tiers, the path in which a reassignment slip in `runBuild` would let tiers run on an unbuilt tree.

### [MEDIUM] The shared-build rerun is wider than the Goal asks

**Location:** internal/gatecli/build.go:44

**Issue:** the Goal asks that, if the crash is the host's, the test tell a crashed toolchain apart from a wrong red-first verdict.
The `noTestRanReason` change and the integration-test check do that.
The rerun changes `lym gate test` for every hub with a shared build; the change description justifies it as the writer's own design decision, and no ruling or added entry licenses it.
The choice to keep it is the parent's.

### [LOW] Two docs still say the build runs once per call

**Location:** docs/overview.md:1214

**Issue:** docs/overview.md:1214-1215 and docs/dotnet-hub.md:68 describe the build as running once per call on this machine; the diff updated the build.go header and doc.go but not these.

### [LOW] RunRecord.Rerun's doc names only tier reruns

**Location:** internal/gateslot/runlog.go:150

**Issue:** the doc reads "set on the record of a tier's one rerun" after a runner crash, a shortage or a memory stop; build records now carry it after a build crash.

### [LOW] The host-crash conclusion rests on claims the branch cannot show

**Location:** _lym/landing/summary.md:5

**Issue:** the description says the test passed on the next run with no change and that the abort shows up in .NET runs on test farms, and concludes the crash is the host's.
No log, run record or reproduction on the branch backs either claim, and the Goal's first point asks to find this out.

## Rejected

- The `!attempt.timedOut` guard in `runBuild` is redundant, since a timeout sets exit 1; it is harmless and no defect.
- Report totals in internal/gatecli/report.go count a crashed build and its rerun as two build runs, which is what ran, matching how tier reruns are counted.
- `buildFailedRun` reading a log that opens with the preface line keeps only the log's last lines, so the preface reaches the failure report only for a short log, where it is accurate.
- A ctx cancelled during the rerun delay reports the first, crashed attempt as a failed build, as `retryTier` returns the first result; correct.
