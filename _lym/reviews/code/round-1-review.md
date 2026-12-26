---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:150
    summary: "After a failed restore, a run of a language row this machine keeps off runs on this machine, though farmdoc.go says a call that waits on peers alone is refused."
    fix: "In `placeTier`, in the case that matches `*farmcaller.UnrestoredError`, test `e.noLocalCandidate()` in place of `e.farmPinned()`; that method is in the same file and holds for a kept-off row and for a pinned call. Change the last sentence of `placeTier`'s doc comment from \"when the call is pinned to the farm\" to \"when this machine is no candidate for it\". The sentence in internal/gatecli/farmdoc.go:381 then holds as written."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/farmcaller/nugetrestore.go:71
    summary: "A restore that succeeds but writes its assets file outside the project's own obj directory, as under UseArtifactsOutput, refuses every pinned and finalize gate with a way forward that cannot clear it."
    fix: "Declare in lymnet/farmcaller/nugetrestore.go an exported error type or sentinel for a restore that exits 0 and leaves no `obj/project.assets.json` beside the project, and return it from `restoreProject` when the `os.Chtimes` error is `fs.ErrNotExist`. Its text names the project, says that the restore succeeded but wrote its result elsewhere, and gives a way forward that works: set `RestorePackagesWithLockFile` to true for the project and restore, so a `packages.lock.json` stands beside it, or keep the project's `obj` directory beside it. In `farmDependencies` (internal/gatecli/farmchoice.go), when `restoreErr` is that error, return it so that `placeTier` still refuses the run with no local candidate, but without the \"run `dotnet restore` in the worktree, and fix what stops it\" text. Unverified: that a lock file under UseArtifactsOutput is written beside the project file, which I did not run; `hasCurrentRestore` needs it there."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:148
    summary: "A pinned call still falls back to this machine when a lock or assets file of the worktree cannot be read, since only an UnrestoredError refuses it."
    fix: "In `farmDependencies`, give the over-the-frame-cap error a sentinel of its own in internal/gatecli. In `placeTier`, let a run for which `e.noLocalCandidate()` holds be refused through `output.Err` on every error of `farmDependencies` other than that sentinel, since farmdoc.go keeps an over-cap run here. For an error that is no `*farmcaller.UnrestoredError`, add a way forward to the refusal: repair or remove the file the error names, restore again where it is an assets file, then re-run the same command."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:760
    summary: "A restore ended by its time bound is reported as a killed process, and the bound is not named."
    fix: "In `restoreProjects`, keep the bound in a variable. When `source.RestoreProjects` returns an error, `ctx.Err()` is `context.DeadlineExceeded` and `e.ctx.Err()` is nil, return `fmt.Errorf(\"the restore took longer than %s: %w\", bound, err)`, as `boundFallback` in internal/gatecli/farmattempt.go words it for the gathering."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:711
    summary: "A failed restore is run again, and its cause printed again, for every later tier run of a call that goes on here, each time up to the 10-minute bound."
    fix: "Keep the error of a failed restore in a field of `execution`, and have `farmDependencies` return the kept error for a later run of the call instead of calling `restoreProjects` again. Do not keep an error once `e.ctx.Err()` is set. Leave a successful restore unkept, since the next read of the worktree shows it."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmcaller/nugetrestore.go:70
    summary: "Stamping the assets file with the time after the restore marks it current even when the project file was edited while the restore ran."
    fix: "In `restoreProject`, read the project file's modification time before the restore starts. After a successful restore, stat the assets file, and only when its time is before the project time read earlier set it to that time with `os.Chtimes`. `hasCurrentRestore` accepts equal times, and an edit made during the restore then still reads as not restored."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:952
    summary: "The doc says only a call whose host is farm is refused after a failed restore, but a finalize call with no --host is refused too, and the later finalize paragraph still sends every unsendable run to the hub's machine."
    fix: "At docs/gate-farm.md:952 name every refused call: one whose host is `farm`, a `--gate finalize` call that never falls back to the hub's machine, and, with F1 fixed, a run of a language this machine is kept off. At docs/gate-farm.md:998, where \"a run that cannot be sent to any farm\" still runs on the hub's machine, except a .NET run whose restore failed."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/envconfig/doc.go:13
    summary: "The env module's doc names only the build-server switches as forced by lym, but a gate run now also drops a module value of DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE."
    fix: "After the sentence \"A module variable of such a name is dropped there.\" add one sentence: a gate run also forces the switch that turns off the .NET SDK's workload update check, and a strand pane does not."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmserve/doc.go:555
    summary: "The package doc's list of what a .NET run's settings turn off lacks NuGet's vulnerability audit."
    fix: "Add NuGet's vulnerability audit to the list in the sentence that opens \"They also turn off telemetry, first-run notices\"."
---

The diff makes all four changes the board entry asks for, and nothing in it falls outside that scope.
The added decision waives the restore measurement, and both the study's preamble and the change description say the effect is not measured.

I ran `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` through `lym gate test --tier 1`, on the farm, and it passed.
So with real `dotnet`, a pinned call is refused when the restore fails, and a later call restores the project and passes on the farm.
Every other finding rests on reading the code.

### [MEDIUM] A kept-off language runs here after a failed restore

**Location:** `internal/gatecli/farmchoice.go:150`

**Issue:** `placeTier` refuses only when `farmPinned()` holds, and that method does not read `e.keptOff`.
With the dotnet row kept off this machine and the host `auto`, a failed restore gives a placement with only a cause, and `placeRun` then runs the tier here.
`noLocalCandidate` counts such a run as one that waits for a peer.
`placeRun`'s doc says it never takes local slots once it may leave the machine, and `farmdoc.go:381` says a call that waits on peers alone is refused.
The change description calls the local run intended, but the package's own doc in the same diff says otherwise.
The affected-set lens reported the same mismatch from the doc's side.

### [MEDIUM] A restore result outside `obj` refuses the gate for good

**Location:** `lymnet/farmcaller/nugetrestore.go:71`

**Issue:** The SDK's `Microsoft.NET.DefaultOutputPaths.targets` moves `BaseIntermediateOutputPath` to `<ArtifactsPath>/obj/` when a hub sets `UseArtifactsOutput`.
`dotnet restore` then exits 0, `os.Chtimes` finds no file beside the project, and the call is told to run `dotnet restore` and fix what stops it.
Nothing stops it, so the same refusal returns every time.
Before the diff such a hub's pinned and finalize gates ran on this machine.
Refusing is right, since the farm cannot learn the packages, but the way forward must be one that works.

### [LOW] An unreadable lock or assets file still unpins the call

**Location:** `internal/gatecli/farmchoice.go:148`

**Issue:** `worktreePackages` returns a decode error from its walk before it checks which projects are restored.
That error is no `UnrestoredError`, so nothing is restored and a pinned call runs here and can exit 0.
`farmdoc.go` says any other failure to send a run goes here unless its call never falls back here.
A damaged file is rare, so this is LOW.

### [LOW] The restore's time bound is not named

**Location:** `internal/gatecli/farmchoice.go:760`

**Issue:** On a stalled feed the context kills `dotnet`, and `spawn.Run` returns the exit error unwrapped.
The refusal then says that the process was killed, not that it ran past 10 minutes.

### [LOW] A failed restore repeats for each tier

**Location:** `internal/gatecli/farmchoice.go:711`

**Issue:** `placeTier` runs once per tier run, and nothing keeps the failure.
A call under `auto` with an unreachable feed pays for the failing restore before each tier it then runs here.
`dependencyCause` and `worktreeToolchain` beside it are read once per call.

### [LOW] The touched assets file can hide an edit

**Location:** `lymnet/farmcaller/nugetrestore.go:70`

**Issue:** The stamp is taken after the restore ends.
A project file saved while the restore ran is older than the stamp, so its new packages are never read, and the farm is sent the old list.

### [LOW] `gate-farm.md` leaves out the finalize call

**Location:** `docs/gate-farm.md:952`

**Issue:** `farmPinned` holds for a `--gate finalize` call with no `--host` too, unless `beam.gate_host` is `local`.
The new text sends "any other call" to the hub's machine, and line 998 says a run that cannot be sent to any farm runs there for finalize calls as well.

### [LOW] The env module's doc misses the new forced switch

**Location:** `internal/envconfig/doc.go:13`

**Issue:** `withDotnetSwitches` drops a hub's value of the workload switch in gate runs, and the pane code in `internal/reedengine/panebin.go` does not.
The doc names only the build-server switches, for both.

### [NIT] The farm server's doc misses the audit

**Location:** `lymnet/farmserve/doc.go:555`

**Issue:** The sentence lists what a .NET run's settings turn off, and `NuGetAudit=false` is now one of them.

## Rejected

- Earlier studies' outcomes still say the gate names a log's last error line (code-affected-set F5): an outcome records what a change did when it acted on that study, and this diff acts on another one.
- A project file dated in the future stays unrestored after every restore (part of code-correctness F5): no path in the repository writes such a time, and the fix for the edit case covers it anyway.
- Two projects in one directory share one assets file, so the second reads as restored: the check judged them so before this diff, and MSBuild does not support two projects sharing an `obj` directory without extra set-up.
- `dotnet format` in `internal/unusedimports` lacks the workload switch: it is a loom format step, and the board entry asks for the builds and tiers a gate runs.
- A tier's or build's own `env` can override the workload switch: `internal/gatecli/doc.go` and `docs/dotnet-hub.md` both say that `env` is applied last.
- The error-line cap can drop one of the three `NU1008` errors: the cap is 12 distinct lines, and the closing summary's copies are merged once trimmed.
- `restoreFailure` uses a narrower pattern than the failure report: it falls back to the whole output when no line matches, so no cause is lost.
- No test covers the local fallback after a failed restore: that path is what the gate did before, and a break in it lands no wrong code, so the test-economy rule admits no finding.
