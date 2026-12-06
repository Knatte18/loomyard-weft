# Fast tests for internal/reedengine and internal/reedcli

The tier2 tests of `internal/reedengine` and `internal/reedcli` took 42–54 s and 27–28 s per run.
This change brings them toward the 15 s target by moving Go's decisions to tier0 and keeping in tier2 only what a live tmux server shows.

## Where the time went

Run alone, `TestOwnWindow_RealTmux` took 8.5 s; in the full package run it took 23 s.
The time was not waits in reed.
It was CPU contention between a dozen tmux-heavy tests running side by side,
plus a serial phase that ran before any parallel test started.
That serial phase came from tests that captured the process-global logger or set process env:
17 s in reedengine and 12 s in reedcli.

## What changed

- Decisions Go makes from tmux listings are pinned at tier0, as table rows over pure functions or over the scripted tmux fake:
  - window placement, ordering and viewer selection;
  - follow;
  - attach selection and the size-mismatch warning;
  - boot-guard candidacy and Down's stop decision;
  - hold-op refusals;
  - the log lines these emit.
  New tier0 files: `ownwindowplan_test.go`, `windoworderplan_test.go`, `attachplan_test.go`, `bindingsplan_oplock_test.go`, `lifecycleplan_test.go`, `strandplan_test.go`.
- Tier2 keeps one test per behaviour only tmux and the OS show. That covers:
  - split direction and the resize hook, which leaves a zoomed window zoomed;
  - remain-on-exit;
  - Resume after a server restart;
  - break-pane keeping a pane's process;
  - teardown ending a shell before its command chain runs;
  - key and click dispatch through a real client;
  - status-format expansion;
  - force-killing hangup-immune children;
  - a server reading no operator config.

  These run as fewer broad parallel tests over fewer server boots and client attaches.
  For example, bindings went from four rigs to one, bar from three to one, and `TestBoot_TmuxConf` from seven servers to two.
- No tier2 test captures the logger any more.
  `reedCLI.watchdogSinkDir` makes the watchdog daemon's durable log sink injectable, and production passes `logger.SetDurableSinkDir` as before.
  The debug-log smoke passes `LYM_REED_DEBUG` to the child process only.
- The long reedcli scenarios are split into independent parallel tests on their own hub copies.
  `TestSmokeLifecycle` became `TestSmokeSessionReconcile` and `TestSmokeAttach`.
  `TestSmokeStateRecovery` became `TestSmokeStaleStateFile` and `TestSmokeOrphanSession`.
  `TestSmokeSwitchDeclinesStencilSeedPass` moved to tier1, since it starts no tmux server.
- The one production change in reedengine: `logColdAddAttribution` holds the cold-add Info line that `AddStrandUnless` logged inline.
- The 2026-12-06 remeasure study's preamble and index entry record that its rank 7 and 8 rows were acted on.

Test counts: reedengine has 85 tier2 and 192 tier0 tests before, 70 and 212 after; reedcli has 15 tier2 and 32 tier0 before, 14 and 33 after.

## Measurements

Each figure is the package's test time from `go test -count=1 -v`, two runs per tier, on a 12-core machine that other work kept heavily loaded.
The load average at each run is given, because the times follow it closely.

| Package | Tier | Before (load ~16–20) | After |
|---|---|---|---|
| `internal/reedengine` | tier0 | 1.29 s, 0.75 s | 0.31 s, 0.43 s |
| `internal/reedengine` | tier1 | 0.54 s, 0.47 s | 0.30 s, 0.30 s |
| `internal/reedengine` | tier2 | 54.3 s, 41.7 s | 9.9 s (load 20), 14.2 s (load 29) |
| `internal/reedcli` | tier0 | 0.53 s, 0.55 s | 1.32 s, 0.78 s |
| `internal/reedcli` | tier1 | 2.57 s, 2.65 s | 6.87 s, 7.69 s |
| `internal/reedcli` | tier2 | 26.7 s, 27.7 s | 21.8 s (load 32), 21.1 s (load 42) |

An earlier tier2 pass on the same tests, under lighter load, took 6.6 s for reedengine and 7.4 s for reedcli.
reedengine's serial tier2 phase went from 16.9 s to 1.3 s.
reedcli's tier1 time grew because the switch smoke moved there from tier2.

## Design decisions

- An assertion was dropped from tier2 only where an existing or new tier0 row pins the same decision.
  One tier2 assertion is gone with no real-Resume counterpart: that the viewer ends on the newest relaunched own window after Resume.
  `TestRelevantWindow` and `TestNewAgentWindowSelected` pin the decision behind it.
- `TestRunButton_StrandNamesTheClickingClientsOwnPane` stays its own parallel test.
  Folded into the prompt test's rig, its `{strand}` read of the main session's client came back empty.
- Three tier2 tests stay serial, because each sets process-wide state no injection replaces:
  - `TestEnsureSession_BootedTrueOnColdSessionFalseOnWarm` (the scrub probe variable);
  - `TestBoot_ReadsNoOperatorConfigAndStartsNonLoginPanes` (`HOME`, which the server inherits);
  - `TestProbeCapability_LeavesTheHubSocketAndNoProbeSocketBehind` (the shared socket directory).

## Merge danger

**Door:** two-way
**Blast radius:** reed
