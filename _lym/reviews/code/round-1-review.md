---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmfault.go#faultedOnFarm
    summary: "A pinned junit tier whose build or collection fails, so that it writes no JUnit file, is closed as a farm fault although the tree is broken; no fixer runs and every resume halts again."
    fix: "Keep the one rerun, but do not count its end as a farm fault when the farm's command itself failed without a results file. In internal/gatecli/farmattempt.go, in the `farmcore.EndNoResultsFile` case, note whether `result.ExitCode != 0`, and set that on the tierResult `noVerdictResult` returns, in a new bool field of `tierResult` (internal/gatecli/tierrun.go) such as `failedWithoutResults`, documented as: the farm's command failed and sent back no whole results file. In `faultedOnFarm` return false for a result with that field set, so `unjudgedRuns.add` counts it as judged, as a run on this machine is (`junitCounter.readInvocation` keeps a non-zero exit when the file is missing). A missing file beside exit 0 stays a farm fault. Correct the doc comment of `faultedOnFarm`, and in docs/gate-farm.md the paragraph that opens `A run the farm gave no verdict, in its attempt and its one rerun, is a farm fault`, to name the exception. Cover it with a tier0 case for `faultedOnFarm`: no verdict with the field set is no fault, and no verdict without it is one."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmfault.go#faultedOnFarm
    summary: "The shortage branch asks only for zero failed tests, so a package that does not compile counts as a farm fault when a shortage marker stands anywhere in the log."
    fix: "In the shortage branch of `faultedOnFarm`, also require that every entry of `result.failures` is explained by the shortage: its own `lines` hold a marker, read with `resourceShortage` over the joined lines, or it is `killed`. A build failure's lines are the compiler's, so it then counts as judged. `goJSONCounter` keeps a package's or a build's first printed lines in `runFailure.lines`; a failure whose marker lies past the kept lines then counts as judged, which is the safe side. Bound to state in the doc comment: a counter that reports no package failures, such as the vstest one, gives no entry to check. Add the build-failure case to the tier0 cases for `faultedOnFarm`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/golangcachefault.go#goCacheFaultPattern
    summary: "The pattern knows only `_cgo_*.go`, not the `<name>.cgo1.go` files cgo writes with the same unchecked writes, so an empty one of those is still judged as the tree's failure and its cache entry stays."
    fix: "Widen the work-directory branch of `goCacheFaultPattern` from `_cgo_\\w+\\.go` to also match `[^/\\s:]+\\.cgo1\\.go` directly under `b<number>/`. Go 1.26 names them so in cmd/cgo/out.go `writeOutput` and lists them for the build in cmd/go/internal/work/exec.go. Add the line `vet: $WORK/b595/binding.cgo1.go:1:1: expected 'package', found 'EOF'` to the test of lymnet/farmserve/runsession_integration_linux_test.go that already holds the `_cgo_import.go` line as `cgoFault`. A file cut short after its `//line` directive reports the package's own file name and cannot be told from a tree failure; leave that case to the drop of entries written while the root was low."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmfault.go#faultedOnFarm
    summary: "A pinned run whose first attempt had no verdict and whose rerun the farm's memory guard stopped for other load carries no unjudged mark, so it counts as a code failure and gets a fixer."
    fix: "Make `faultedOnFarm` also return true for a result whose `record.Host` is set and for which `stoppedOnSlicePressure(result)` holds. `markRerun` sets `pressureStop` only when both attempts were pressured, and `unjudgedRuns.add` and `failedRunLabel` test `pressureStop` first, so that case keeps its own line. A slice-pressure stop already excludes a failed test and a package failure with no kill. Extend the doc comment and add the case to the tier0 cases for `faultedOnFarm`. Leave a rerun that crashed its test runner after a first attempt with no verdict as judged: one crash is no evidence that the code is not its cause."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/run.go#runTest
    summary: "`closeHalted` prints the unjudged line only when the halting run is itself a farm fault, so an earlier farm fault followed by another halt, such as a slot that could not be acquired, reads as a failed gate and gets a fixer."
    fix: "In `closeHalted`, replace the condition `end.farmFault` by one that holds when any run of the call was a farm fault and the call was not cancelled: `len(failed.unjudged.faulted) > 0 && exe.ctx.Err() == nil`. `closingLine` already returns an empty line when a failed run judged the code. Unverified: whether a test asserts that no line follows a halt of another kind; search the callers of `runTest` in the package's tests first."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/cachefault.go#mendCaches
    summary: "A failed `dropWrittenSince` skips `dropDamaged`, and a failed drop is only logged while the caller still prints that the farm has dropped the entries."
    fix: "In `mendCaches`, run both drops and join their errors with `errors.Join`, so one failure does not skip the other. In internal/gatecli/farmattempt.go, `EndCacheFault` case, drop the claim `, whose entries the farm has dropped` from the cause, since the result does not carry whether the drop succeeded. Search internal/gatecli's tests for that wording and change it there too."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmfault.go#needsPeer
    summary: "A guard step never counts as needing a peer, so in a call whose earlier runs stay on this machine or are carried green, a build skew that only the guard meets shows after those runs have taken their slots."
    fix: "Drop the `run.guardStep` exemption. `execution.guards` is filled from the scope before the call's first run (internal/gatecli/run.go, `guards: sc.guards`), so the comment that a guard's content is settled only as it starts is not true. For a guard step, build the run as `runGuard` does, with `guardStepRun(e.cfg, resolveRunDir(e.request.root, run.invocations[0].dir), run.number, e.guards[run.number], e.request)`, treat an error as not needing a peer so `runGuard` reports it, and pass the result through the same `farmBar` and green checks. Correct the doc comment. Add a row to the `awaitPeersAhead` cases of internal/gatecli/farmchoice_test.go with a guard step as the second run."
  - id: F8
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: contracts/specs/gate-timed-host-spec.md:17
    summary: "The rule `lym gate timed-host-rule` prints still sends a whole timing comparison to `--host local` when the farm cannot run one side, which the operator rule in the Goal forbids as a way forward."
    fix: "The author must choose. Either replace the sentence `When the farm cannot run one side of a comparison, the whole comparison, its earlier calls included, runs again with --host local.` and the two lines that define it with a report to the parent, and align the earlier line that allows `--host local`; or record that comparisons of measured times lie outside the operator rule and leave the spec as it is. In the second case, narrow the change description's bullet `No way forward of a farm failure names --host local any more.` to the gate's own messages."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:626
    summary: "The guide and `budgetdoc.go` say every budget re-run the farm cannot do runs on this machine; for a call pinned to the farm it now stays unconfirmed."
    fix: "In docs/gate-farm.md, at `A re-run the farm cannot start` and `So does one that ends with no verdict on the farm`, and in internal/gatecli/budgetdoc.go lines 23-25, add that a call placed by `--host farm` or `beam.gate_host: farm`, a finalize call and a kept-off language row never run it on this machine, so their farm time is unconfirmed. `localRerunBar` in internal/gatecli/farmchoice.go names the three cases."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/python-hub.md:230
    summary: "Three texts say a tier with a JUnit file over 32 MiB runs again on this machine, and one gives a local rerun as the source of `node_modules`; a pinned call now reruns on a peer."
    fix: "In docs/python-hub.md:230, docs/typescript-hub.md:308 and internal/gatecli/countersdoc.go:48, replace `the tier runs again on this machine` with the wording docs/gate-farm.md uses, `the tier runs again as after any attempt with none`. In docs/typescript-hub.md:119, drop `, such as a local rerun after a farm attempt` and say instead that the worktree's `node_modules` also comes from a tier run placed on this machine, without naming `--host local`."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/webstercli/verify.go:47
    summary: "The help of `lym webster verify` and the file comment list the failures that judged no code without the farm fault, which the verb now refuses the same way."
    fix: "Add the farm fault to the list in the help text and in the file comment at lines 8-9, and say that its way forward is to run the verb again once `lym gate status` shows that the farm takes runs. Search for a test or golden that pins the help text and change it too."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:27
    summary: "Comments that list the unjudged or no-verdict causes were not extended with the farm fault or the damaged build cache, though the diff extended their siblings."
    fix: "Add the farm fault to internal/gatecli/doc.go lines 27-29 and 149-150 (the farm fault line outranks the pressure line and the prebuilt-lost line), the `runWithFixer` comment in internal/gatecli/detachfixer.go, internal/loomshed/verifygate.go lines 102-104 and internal/weaverengine/verify.go line 166. Add the damaged build cache to the no-verdict lists in internal/gatecli/farmattempt.go near line 528 and internal/gateslot/runlog.go line 98."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:191
    summary: "The reason given for refusing a run agent's whole tmux-tier call under `--host farm`, that a run with no verdict may be rerun on this machine, no longer holds for that host."
    fix: "In internal/gatecli/doc.go:191 and the `tmuxTierRefusal` comment in internal/gatecli/run.go, replace the reason with one that holds: tests a passing farm run skipped for what the farm lacks still run on this machine."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: docs/gate-farm.md:899
    summary: "The guide says the free-space floor is never more than half the root's size, but `floorMB` never goes below 4096 MB, so a root under 8192 MB has a floor above half its size."
    fix: "Replace `though never more than half the root's size` with wording that limits only the added share, such as: `The share for running runs never raises that past half the root's size.`"
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description calls the door two-way, though the diff adds the field `cache_fault` to the run result that a farm server writes and another machine's binary reads."
    fix: "Set the line to `**Door:** one-way`, as the final-summary spec does for a record format another binary reads. The description's `Check by hand` section already says what an older farm sends."
---

The change reaches the five goal points, but its farm-fault test is too wide in one place: it hides a tree that does not build.
I read the code and ran no build, test or gate.
The three lens forks all reported.

### [BLOCKING] A failed build in a junit tier is reported as a farm fault

**Location:** `internal/gatecli/farmfault.go`, `faultedOnFarm`

**Issue:** `cargo-nextest` ends with exit 101 on a build failure and writes no JUnit file.
The farm then sends no results chunks, so `farmcore.AttemptEndOf` returns `EndNoResultsFile` and `runFarmAttempt` returns a result with `noVerdict` set.
The rerun on a peer ends the same way, and `faultedOnFarm` is true for any `noVerdict`.
The call closes with the farm fault line, `verifytree` reads `FarmFault`, and Finalize halts as the transient `no-failing-run`.
No fixer sees the compile error, and each resume repeats the halt.
A pytest or vitest run that fails before it writes its file ends the same way.
On this machine `junitCounter.readInvocation` keeps the non-zero exit when the file is missing, so the same tree fails the gate there.

### [MEDIUM] A build failure beside a shortage marker counts as a farm fault

**Location:** `internal/gatecli/farmfault.go`, `faultedOnFarm`

**Issue:** `failedOnShortage` searches the whole log for a marker such as `cannot fork`, and `record.Failed` counts tests, not packages.
A package that does not compile, in a run whose log holds a marker in both attempts, is therefore not judged.
The slice-pressure rule in `internal/gatecli/tierrun.go` also asks `failedBeyondKills`, which sees package failures; this rule does not.

### [MEDIUM] An empty `.cgo1.go` file is not recognised

**Location:** `lymnet/farmserve/golangcachefault.go`, `goCacheFaultPattern`

**Issue:** The Goal asks to detect the failure in "a generated third-party cgo file".
`writeOutput` in Go's `cmd/cgo/out.go` writes `<name>.cgo1.go` with unchecked `fmt.Fprintf` calls, as it does `_cgo_import.go`.
A full root can leave one empty, and the resulting parse error matches no branch of the pattern.

### [MEDIUM] Two different farm faults in a row count as a code failure

**Location:** `internal/gatecli/farmfault.go`, `faultedOnFarm`, with `markRerun` in `internal/gatecli/farmroute.go`

**Issue:** With a cache fault first and a slice-pressure stop in the rerun, `noVerdict`, `shortage`, `crash` and `pressureStop` are all empty.
`unjudgedRuns.add` then takes its default branch and sets `judged`.
The Goal says such a case is "never handed to a fixer".

### [LOW] A halt of another kind drops the farm fault line

**Location:** `internal/gatecli/run.go`, `closeHalted` in `runTest`

**Issue:** The log then holds a failed run and no unjudged line, so `failedWithNoFailingRun` is false and Finalize spawns a fixer although no run judged the code.

### [LOW] A failed cache drop is reported as done

**Location:** `lymnet/farmserve/cachefault.go`, `mendCaches`

**Issue:** The drops share one closure that returns at the first error, and the error goes only to the farm's log.
The caller's text states the drop as a fact.

### [LOW] The early peer check skips guard steps

**Location:** `internal/gatecli/farmfault.go`, `needsPeer`

**Issue:** Goal 4 asks that "a skew shows before any slot wait or tier runs".
A guard step's tests are known before the first run, but the check passes over it.

### [LOW] The timed-host rule names `--host local` as the way forward

**Location:** `contracts/specs/gate-timed-host-spec.md:17`

**Issue:** The Goal says of `--host local`: "never name it in a way forward".
The spec does so for a comparison the farm cannot run.
It is a rule for measured times, so whether the operator rule covers it is the author's call.

### [LOW] The budget re-run texts lack the pinned exception

**Location:** `docs/gate-farm.md:626`

**Issue:** `localRerunBar` now keeps a pinned call's budget re-run off this machine, against what the guide and `internal/gatecli/budgetdoc.go` say.

### [LOW] Local-rerun wording left in the language guides

**Location:** `docs/python-hub.md:230`

**Issue:** The diff corrected the JUnit size sentence in `docs/gate-farm.md` only.
The same claim stands in `docs/typescript-hub.md` and `internal/gatecli/countersdoc.go`.

### [LOW] The webster verify help omits the farm fault

**Location:** `internal/webstercli/verify.go:47`

**Issue:** The verb refuses a farm fault through `Unjudged()`, but its help neither lists it nor gives its way forward.

### [LOW] Lists of unjudged causes left incomplete

**Location:** `internal/gatecli/doc.go:27`

**Issue:** A reader of these comments learns that a farm fault stops a `--stop-on-fail` call or gets a fixer, which is wrong.

### [LOW] The tmux-tier refusal gives a reason that no longer holds

**Location:** `internal/gatecli/doc.go:191`

**Issue:** A `--host farm` call with no verdict now reruns on a peer, never on this machine.
The refusal itself still stands.

### [LOW] The guide misstates the free-space floor of a small root

**Location:** `docs/gate-farm.md:899`

**Issue:** `floorMB` returns at least 4096, whatever the root's size; only the per-run share is limited by half the root.

### [LOW] The door is called two-way over a changed wire record

**Location:** `_lym/landing/summary.md`

**Issue:** The final-summary spec says the door is one-way for "a record or board format another binary reads".
`RunResult` crosses from the farm's binary to the caller's.

## Rejected

- `lens:code-scope` finding 1, calls under `auto` and `farm-first` still rerun on this machine: those settings name this machine as a candidate, the rerun gives a real verdict, and changing it would change what the settings mean. The change description states the limit to pinned calls.
- `handler`, a farm fault beside a runner crash prints only the farm fault line: both mean that no run judged the code, and the halt is the same.
- `handler`, the scheduler's holder count can miss a release and a grant between two readings: the count then stays equal, so the floor it leads to is the same.
- `handler`, `TestRunSession` lost its installed-runner rows for a passing command: the low-space assertion moved to a scripted run in the same file, and the change description says where the runner is still covered.
- `handler`, the unrun test `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`: the change description names it with the call that runs it.
