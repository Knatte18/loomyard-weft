---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/bootstrap_test.go:38
    summary: "The Idea's \"mark top-level tests parallel where they share no process-wide state\" is built only for the tier2 tests and one tier0 guard; many tier0 tests that touch no process state (TestMustSpawnDriver and others) still run serially, and the change description's \"What stays serial\" presents only the cobra and t.Setenv tests as staying serial."
    fix: "In internal/loomcli, add t.Parallel() right after tiergate.Require(t, 0) to each top-level test that lacks it and whose body and helpers call no t.Setenv, t.Chdir or logcapture, and swap no package variable or cobra global. Start with the pure table tests in bootstrap_test.go: TestMustSpawnDriver (line 38), TestResolveDriverStrandAction, TestDispositionForHandshake and TestResolveStatusStrandAction. Then do the rest of the serial list in arm_seed_test.go, sharedbootstrap_test.go, seedinput_test.go, step_test.go and the other tier0 files. Unverified: which of the start_driver_test.go, start_midmerge_test.go, cli_test.go, circling_test.go, validate_test.go and parity_test.go tests swap package-level seams; read each body before marking it. Give each test that stays serial a comment naming the state it touches, as PATTERN-test-speed requires. Then rewrite the \"What stays serial\" bullet in _lym/landing/summary.md (lines 46-49) to name every remaining class: the cobra global, t.Setenv, and the logcapture swap of the process-global logger (looparm_test.go:28, looplock_test.go:104, landingdeps_test.go:288)."
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:27
    summary: "Commit 547298fb5's message says thirteen tmux-tier tests became parallel besides the repository-scan guard. The diff adds t.Parallel to twelve tier2 tests and one tier0 guard, thirteen in all."
    fix: "In the \"What changes\" bullet of _lym/landing/summary.md (line 27), state the count the diff bears out: twelve tmux-tier tests and the tier0 repository-scan guard. If the branch's commit message is reworded before landing, change \"Thirteen top-level tmux-tier tests\" to \"Twelve top-level tmux-tier tests\"."
---

### [LOW] Tier0 tests with no process state stay serial, and the description presents a partial list of what stays serial

**Location:** `internal/loomcli/bootstrap_test.go:38`

**Issue:** The board entry's Idea asks to mark top-level tests parallel where they share no process-wide state.
The tier2 gate runs `LYM_TEST_TIER: 0-2` (`_bolt/_lym/config/gate.yaml:31`), so tier0 and tier1 serial tests sit in the tier2 run's serial phase.
A survey of the package's top-level tests turns up many tier0 tests with no `t.Parallel` and no comment naming process state.
`TestMustSpawnDriver` (`bootstrap_test.go:38-63`) is one: a pure table over `mustSpawnDriver`.
`pattern/PATTERN-test-speed.md:232-233` requires `t.Parallel` unless a test touches process-global state, with a comment naming that state.
The change description's "What stays serial" (`_lym/landing/summary.md:46-49`) names only the `cobra.EnableTraverseRunHooks` test and the `t.Setenv` tests.
It leaves out the logcapture tests (`looparm_test.go:28`, `looplock_test.go:104`, `landingdeps_test.go:288`) and the tier0 tests that stay serial for no stated reason.
The remaining serial phase is 4.0 s by the description's own figure, so the effect on the wall is small. Hence LOW.

### [NIT] The commit message overcounts the newly parallel tmux-tier tests by one

**Location:** `_lym/landing/summary.md:27`

**Issue:** Commit `547298fb5` says "Thirteen top-level tmux-tier tests … They now call t.Parallel, as does the repository-scan guard", which makes fourteen.
The diff adds thirteen `t.Parallel()` lines.
Twelve are in tier2 tests, and one is in the tier0 guard `TestDriverChoiceSingleSiteInvariant_OnlyLoomcliReadsTheSeedDriverField` (`bootstrap_test.go:586`, `tiergate.Require(t, 0)`).

## Focus verdicts

- **Process-wide state in the newly parallel tests:** not a defect.
  - None of the thirteen calls `t.Setenv` or `t.Chdir`, or swaps a package variable or cobra global.
  - The in-process paths in `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver` and the attach-probe, lead-seat and gate tests read only read-only package tables.
  - `claudeengine.LymBinary` and `TMUX_TMPDIR` are set once in `TestMain`/`tmuxkit.Main`.
  - `logger`'s `os.Setenv` runs only from cmd/lym's root hook.
  - `startOK` copies `skipWalkPush` before appending, so the shared slice is never written.
  - The tests that stay serial run before the parallel phase starts, so their `t.Setenv` never overlaps a parallel test.
- **Cross-test isolation outside the process:** not a defect. Each test scopes its processes, server and files to itself:
  - each copies its own hub into its own temp dir;
  - the tmux socket key is `reedengine.ServerName(hubPath)`;
  - drivers and step processes are found by cwd equal to the test's own worktree, the watchdog by its `--hub-path`, and the leftover-process sweep by the test's own temp root plus a separator.
  - `TestSmokeStatusStrandAcrossDriverSeeds` and the drivingsurface subtests already ran in parallel on the same fixtures.
- **Timing under added load:** not a defect. The diff changes no deadline, poll or sample window.
  - The concurrent-bootstrap sampler in `TestSmokeBootstrapLifecycle` gets coarser as `/proc` holds more processes. That can only miss a transient double spawn, never fail falsely. The description already lists it under "To check by hand".
  - `waitForCurrentProducer` observes Discussion-Write inside its roughly two-second window, and the kill follows within milliseconds of that observation.
  - The after run passed 2305/2305.
- **TMUX in TestSmokeStart_NeverAttachesAndAddsNoOperatorStrand:** not a defect.
  - In the base, only the second `lym loom start` child depended on `TMUX`, and it still receives it. `lymbin.runUntilDone` appends extra variables to `os.Environ()`, and `os/exec` keeps a repeated key's last value.
  - `list-clients` selects its server with `-L`.
  - `t.Setenv`'s restore ran before the reed teardown, so the teardown never saw `TMUX` in the base either.
- **Comments and docs left behind:** none stale. No comment in `internal/loomcli` or a repository document says one of these tests runs serially. The repository requires a comment only of a test that stays serial (F1).
- **Scope against the board entry and its added decision:** the measurement, marking, no-split and fabricengine points are met, with F1 as the gap. One base run and one after run of `./internal/loomcli -count=1` were made. Their gate records confirm 99.4 s → 67.8 s wall and 92.7 s → 55.8 s package time. The description says the figures come from single runs.
- **Claims and Merge danger:**
  - The file list matches the diff.
  - The `os/exec` duplicate-key claim holds.
  - The 37 s package saving matches 92.7 − 55.8.
  - The test count is F2, and the serial-test account is F1.
  - `two-way` / `tests` fits a diff that touches only `_test.go` files and no record, config or outward push.

## Rejected

- code-scope finding 2 ("cut git spawns in the serial ones" has no change): the serial tests the Idea aimed at, the tmux-tier smoke tests, no longer run serially, so the step is moot. The description records the measured reason: the remaining serial phase is 4.0 s.
