---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The two-way door and the gatecli blast radius name less than the diff changes, since it adds a notice kind and a field to run records other lym binaries read and changes the exit code of every gate call whose build shell dies of a crash signal.
    fix: "In `_lym/landing/summary.md`'s `## Merge danger` section, set the `**Door:**` line to `one-way`, since the diff adds the `rerun-loaded` notice kind and the `host_busy_share` field to the run records in `internal/gateslot/budgetrecord.go` that any lym binary's `lym gate report` and detached-run readers load, and writes a second build record per crashed call. Set the `**Blast radius:**` line to `gate`, since `build.go`'s switch to `gaterun.TierExitCode` changes the exit code a crashed build gives every caller of `lym gate test`, verify gates included, from 1 to 128 plus the signal."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/tierrun_test.go:628
    summary: No row of TestRunBuild reaches a build shell killed directly by a crash signal, the path the switch to gaterun.TierExitCode opens and the one a real toolchain abort takes, so putting exitCodeOf back passes every row.
    fix: "In `TestRunBuild`, change the `ABuildThatCrashesTwiceFailsOnTheRerun` row's command from `countRun + fmt.Sprintf(\"exit %d\", abort)` to `countRun + \"kill -ABRT $$\"`, keeping `wantRuns: 2`, `wantExit: abort` and `wantAnnounced: true`. Unverified: that the row then fails with `build.go:136` reverted to `exitCodeOf`, and that the test shell's core-dump limit lets the signal end it without a core file."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Package time budget under host load
    summary: The idle-host paragraph says the missing budget notice shows internal/gatecli within the 60s default, but a package within its 110s exemption gets no notice outside a finalize call, so only the 44.6s wall time bounds it.
    fix: "In `_lym/landing/summary.md`, replace the bullet that opens `The run passed in 44.6s wall` so its second sentence reads: `The call ran this one package, so its test time is at most the call's 44.6s wall time, within the 60s default and its 110s exemption.` Drop the claim that the absence of a budget notice shows it."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/build.go:100
    summary: When a crashed build's rerun cannot start, rerunCrashedBuild logs the refusal only to logger.Warn, so stderr announces a rerun and then nothing says it never ran.
    fix: "In `rerunCrashedBuild` in `internal/gatecli/build.go`, in the `refusal != \"\"` branch, also print a line to `e.request.stderr` with `printLine`, such as `gate test: the rerun of the build before <tier> could not start, so its crash stands: <refusal>`, beside the existing `logger.Warn`."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/budget.go:282
    summary: budgetRerun reads the host load before every budget re-run, so a re-run on the farm waits a one-second window whose share is then thrown away.
    fix: "In `budgetRerun` in `internal/gatecli/budget.go`, read `busyBefore` only when `result.record.Host == \"\"`, the first run having run on this machine; leave it 0 otherwise. The after-read at line 316 still covers a farm re-run that falls back to this machine."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/runlog.go:137
    summary: The RunnerCrash and Rerun field docs say they mark a tier run, but build records now carry both.
    fix: "In `internal/gateslot/runlog.go`, change the `RunnerCrash` doc to say it names the signal that ended a tier run with no failing test, or the shared build; and change the `Rerun` doc's first line to say it is set on the record of a tier's or the shared build's one rerun."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/dotnet-hub.md:68
    summary: The dotnet hub doc says lym runs gate.build once per call on this machine, and does not say a build that crashes now runs once more.
    fix: "In `docs/dotnet-hub.md`, after the sentence on `shared_build: true` at line 68, add: `A build on this machine that exits 128 plus a crash signal's number, as an Internal CLR error's SIGABRT gives, runs once more after the tier rerun's delay, and the rerun's result is the build's.`"
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gaterun/attempt.go:189
    summary: The TierExitCode doc speaks of a finished tier command, but the shared build now reads its exit code through it too.
    fix: "In `internal/gaterun/attempt.go`, change the `TierExitCode` doc's first line to `TierExitCode returns the exit code of a finished tier or build command from the error of its wait, 0 when it is nil.` and its second sentence's subject to `a test runner or toolchain that died of one`."
  - id: F9
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/doc.go:583
    summary: The diff merges the two sentences on a farm follow-up run that gives the lease up into one, a rewording of behaviour it leaves alone that no goal point asks for.
    fix: "In `internal/gatecli/doc.go`, restore the two lines `// A follow-up run the farm cannot start, such as one a draining listener refuses, gives the lease up.` and `// So does one that ends with no verdict on the farm.` in place of the merged sentence."
---

### [MEDIUM] Merge danger names a two-way door and a gatecli blast radius

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The diff adds the `rerun-loaded` notice kind and the `host_busy_share` field to the run record format in `internal/gateslot/budgetrecord.go`, and a crashed call now writes two build records.
Run records are read by other lym binaries, such as another worktree's `lym gate report`.
The rubric counts a record-format change another binary reads against a `two-way` call.
The build's exit code now goes through `gaterun.TierExitCode` (`internal/gatecli/build.go:136`), so a build shell killed by a crash signal exits the call with 128 plus the signal, where it gave 1 before.
Every caller of `lym gate test`, verify gates included, sees that, which is wider than `gatecli`.

### [MEDIUM] The signalled-shell build crash is untested

**Location:** `internal/gatecli/tierrun_test.go:628`

**Issue:** Every crash row of `TestRunBuild` ends in `exit 134`, a normal exit, so `exitCodeOf` would read it as 134 too.
The case where the build's shell dies of SIGABRT itself, which is what a single-command shell running an aborting toolchain gives, reads as 1 under `exitCodeOf` and gets no rerun.
That is the case the motivating CLR crash can take, and no test would catch the build going back to `exitCodeOf`.

### [LOW] The idle-host evidence rests on a missing notice that proves nothing

**Location:** `_lym/landing/summary.md#Package time budget under host load`

**Issue:** `judgeBudget` gives a notice to a package within its budget only for a droppable exemption, and `policy.droppable` is set only for a finalize call.
`internal/gatecli` has a 110s exemption, so any time up to 110s gives no notice on this tier-1 call.
The 44.6s wall time of a call that ran this package alone does bound its test time under 60s, so the conclusion holds, but not for the reason given.
The 1248 passed tests show that the command ran the package.

### [LOW] A crashed build's rerun that cannot start leaves no trace in stderr

**Location:** `internal/gatecli/build.go:100`

**Issue:** `rerunCrashedBuild` prints the rerun announcement (`build.go:89-90`), and when `attemptBuild` then refuses, it only calls `logger.Warn` before returning.
The first crash stands as the build's failure, and the user sees a rerun announced with nothing after it.

### [LOW] Farm budget re-runs pay for a load read they discard

**Location:** `internal/gatecli/budget.go:282`

**Issue:** `busyBefore` is read before every rerunner call, a one-second `hostLoadWindow`.
`budgetRerun` keeps the share only when `again.record.Host == ""`, so a re-run on the farm waits that second for nothing.

### [LOW] Record field docs still say runner_crash and rerun mark tier runs only

**Location:** `internal/gateslot/runlog.go:137`

**Issue:** `RunnerCrash` is documented as ending "a tier run", and `Rerun` as "set on the record of a tier's one rerun".
`buildCrash` and `rerunCrashedBuild` now set both on build records.

### [LOW] The dotnet hub doc does not mention the build's crash rerun

**Location:** `docs/dotnet-hub.md:68`

**Issue:** The doc that describes `shared_build` for dotnet hubs, the hubs whose CLR crash prompted this change, still says the build runs once per call on this machine.

### [NIT] TierExitCode's doc names only tier commands

**Location:** `internal/gaterun/attempt.go:189`

**Issue:** The build step now calls `gaterun.TierExitCode`, while its doc describes a finished tier command and a test runner.

### [NIT] Unrequested rewording of the farm follow-up sentences

**Location:** `internal/gatecli/doc.go:583`

**Issue:** Two sentences about a farm follow-up run that gives its lease up become one with the same meaning.
The behaviour they describe is untouched, and no goal point asks for the change.

## Rejected

- A build that crashes twice closes the call as a judged failure, without `gateslot.RunnerCrashLine`, while a tier that crashes twice closes unjudged: the package doc already states that the closing line needs no failed build beside the crashed runs, and the Goal asks only for the one rerun.
- The load probe counting the call's own processes: tiers of one call run in sequence, `--copies` copies finish inside the attempt before the after-read, and the re-run's tied child is waited on, so both reads fall while the call runs no command of its own.
- A crashed build on the farm getting no rerun: a farm build crash ends the farm tier run with 128 plus the signal and no failing test, so `farmRerunCause` reruns the tier on this machine, where the local build then gets its own rerun.
- A farm re-run that falls back to this machine using a `busyBefore` read before the farm attempt: the share can only rise from that, and the after-read lies right after the local re-run.
