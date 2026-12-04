---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Test results on the farm"
    summary: The proof the Goal asks for is incomplete, since the after runs on the farm still fail gitkit's rundir test and tmuxkit's TestSetEnv because the farm ran the base lymfarm build.
    fix: "Leave the code in place and defer to the run's parent. The Goal's Idea asks for the same whole farm runs with every failure gone; the after table still lists gitkit TestRunDirectory_HoldsEveryTempFileAndIsGoneAfterTheRun and tmuxkit TestSetEnv in tier0, tier1 and tier2. Closing it needs whole tier0, tier1 and tier2 --host farm runs against a farm serving this branch's lymfarm, which the fixer cannot deploy. The parent chooses between accepting the in-tree farmserve tests (TestRunSettings, TestRunnerMode) as the proof, or having the farm serve this build and rerunning before landing."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/runner.go:145
    summary: With GOTMPDIR no longer in the override set, a GOTMPDIR the caller sends reaches the farm command unchanged and can point outside the run, which the package doc's override contract rules out.
    fix: "In internal/farmserve/runner.go, where gaterun.FinalEnv is built, add GOTMPDIR to the final environment's Unset list beside sessionBusEnv (for example Unset: append(slices.Clone(sessionBusEnv), \"GOTMPDIR\"), or a goLanguage-owned unset list if the fixer prefers to keep it with the Go settings). In internal/farmserve/runner_integration_linux_test.go TestRunnerMode, add a GOTMPDIR entry pointing at a caller path to the sent environment, so the existing must-be-absent check on GOTMPDIR catches a sent value too. Unverified: the type of sessionBusEnv (assumed []string from its use as Unset) and that FinalEnv.Unset removes a sent entry rather than only an inherited one; read gaterun.FinalEnv before editing."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/proc/memorycap_test.go:17
    summary: The cap comments quote a measured 160 MB on a 16-CPU host, a case the same diff changes by running the child at GOMAXPROCS=2, so the figure no longer describes the child the cap sits above.
    fix: "In internal/proc/memorycap_test.go (testMemoryCap's comment) and internal/testcover/runner_test.go (standInMemoryLimit's comment), drop the clause quoting some 160 MB on a 16-CPU host. State the reason without the figure: a data-segment cap counts each thread's reserved stack, so the cap sits well above a Go child's baseline mapped data, and below the over-cap child's megabytes."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: The blast radius names farmserve alone, but the diff also changes RunTiedChild's cancel path, which every gate tier run takes locally and on the farm.
    fix: "In _lym/landing/summary.md, change the Merge danger line to **Blast radius:** gate, which covers both the farm run's environment and the gate's child cancel."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-tests
    location: internal/gaterun/child.go:81
    summary: The group kill on a cancel before the tied handle exists has no test that fails when it breaks, since CallerCancelEndsTheAttempt reaches the window only under load.
    fix: "Two choices for the run's parent: build a seam that lets a test fire the cancel between proc.StartTied's return and tied.Store, and add a row asserting no marked process is left and the attempt ends well under the wait delay; or record a `No test seam` entry naming this race, since the window cannot be entered deterministically without one and a test-only hook in a production file meets PATTERN-test-only-code."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Skips on the farm that a local run does not have"
    summary: The ten dotnet-is-not-on-PATH skips are a difference the farm can remove, which the Goal's Idea keeps as a skip only when the farm cannot remove it, and the summary defers it as separate work without a ruling.
    fix: "Leave the code in place and defer to the run's parent, who rules whether installing .NET on the farm is this task's work or a board note for a new task. The skips name their cause, so nothing passes silently."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gaterun/child.go:82
    summary: When proc.StartTime cannot read the child, KillTree returns false with no error, so the group kill is skipped silently and the cancel falls back to the child alone with no log line.
    fix: "In internal/gaterun/child.go, in the handle == nil branch, keep StartTime's ok result and, when it is false or KillTree reports false with a nil error, log a logger.Warn naming the pid and that only the child was killed, before cmd.Process.Kill()."
---

### [MEDIUM] The after runs do not show every failure gone

**Location:** `_lym/landing/summary.md`, "Test results on the farm"

**Issue:** The Goal's Idea asks for the same whole farm runs as proof, every failure gone.
The after table keeps gitkit's rundir test and tmuxkit's `TestSetEnv` failing in all three tiers, explained by the farm serving the base `lymfarm`.
The explanation is plausible, and `TestRunSettings` and `TestRunnerMode` pin the farmserve change in-tree, but the asked-for proof is missing and only the parent can rule it sufficient or have the farm redeployed.

### [LOW] A sent GOTMPDIR now passes through to the farm command

**Location:** `internal/farmserve/runner.go:145`

**Issue:** The run's environment takes the caller's sent entries, and only `gaterun.FinalEnv` replaces them (`internal/farmserve/doc.go:244-249`).
Before the diff its `Set` overrode `GOTMPDIR`; now nothing does, so a gate-set or changed `GOTMPDIR` on the caller would point the run's go command and `t.TempDir` at a caller path.
No gate code sets `GOTMPDIR` today, so the exposure is latent; `TestRunnerMode` sends none, so its new absence check would not catch it.

### [LOW] Cap comments quote a figure the diff's own GOMAXPROCS change makes stale

**Location:** `internal/proc/memorycap_test.go:17`, `internal/testcover/runner_test.go:22`

**Issue:** Both comments justify 256 MB by "some 160 MB on a 16-CPU host", measured at the host's default `GOMAXPROCS`.
The same commit runs the children at `GOMAXPROCS=2`, so the quoted case is no longer the one the cap guards, and the figure is a perishable host specific besides.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`, "Merge danger"

**Issue:** `RunTiedChild` in `internal/gaterun/child.go` runs every tier's and the build's shell, local or farm; its cancel change can affect every gate run, beyond `farmserve`.
The `two-way` door holds: the diff changes no record format, config meaning or data, and pushes nothing.

### [LOW] The cancel race fix has no deterministic test

**Location:** `internal/gaterun/child.go:81`

**Issue:** `TestRunAttempt/CallerCancelEndsTheAttempt` cancels on the first output, after the start, and reaches the window before `tied.Store` only under load; the summary reports 40 idle runs passing before the fix.
The behaviour broke before, so a test that pins it, or a recorded reason there is none, is owed.

### [LOW] The dotnet skips are a removable difference left without a ruling

**Location:** `_lym/landing/summary.md`, "Skips on the farm that a local run does not have"

**Issue:** The Aim is everything running and passing on the farm, and the Idea keeps a skip only for a difference the farm cannot remove.
A missing `dotnet` is removable by provisioning, which lies outside this diff; the summary's "separate work" is the writer's call and needs the parent's.

### [NIT] A failed start-time read skips the group kill silently

**Location:** `internal/gaterun/child.go:82`

**Issue:** `startTime, _ := proc.StartTime(pid)` drops the failure, and `KillTree` with an empty start time returns `false, nil` (`internal/proc/tied_linux.go:64-67`).
The window where the read fails, a child already reaped, is narrow, and the post-run `killLeftovers` still reaches the group once the handle exists, so only diagnostics are lost.

## Rejected

- The cap rising from 128 MB to 256 MB is no loosened check: the within-cap child keeps 16 MB and the over-cap children 384 MB, so every row still separates a child the cap admits from one it ends, and each test still checks what its name states; the 256 MB is the input under test, not a tolerance of an assertion.
- Commit `2bbabd401`'s 160 MB on a 16-CPU host is a diagnosis of the base failure, not a claim of improvement; the evidence for the change is the farm tier1 and tier2 runs where `TestRunMemoryCapped` and `TestRunAlone/MemoryCapped` pass, tests that pin the changed path. The stale copy of the figure in the code comments is F3.
- A pid reaped and reused inside the `handle == nil` window: `KillTree` kills only a group some live process reports, and Linux keeps a pgid unassigned while any member lives, so only a reused pid leading its own group in a microsecond window is exposed; no finding.
- The group kill followed by `cmd.Process.Kill()`: the second call hits a zombie or returns `os.ErrProcessDone`, which exec treats as success; harmless.
- `GOTMPDIR` in `docs/research/gate/septim-farm-study.md` is a dated measurement report and exempt; `tools/machinecost/newbinary.go` sets its own for a local build and is no farm consumer.
- Missing `Root-Cause:` trailers on the gaterun and memory-cap commits: the rubric's rule asks for the trailer on a commit of the range, and the farmserve commit carries one naming the defect it removes.
