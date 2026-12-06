# Fast tests for internal/reedengine and internal/reedcli

The integration tests of `internal/reedengine` and `internal/reedcli` took 42–54 s and 27–28 s per run.
This change cuts them to 8–12 s and 8 s by moving Go's decisions into table-driven tests that start no tmux server,
and by keeping in the integration tests only what a live tmux server shows.
It follows the rewrite that took `internal/fabricengine` from about 2 min to under 20 s.

## Where the time went

The package time followed the machine's load and the total work of the tmux-heavy tests running side by side,
not any one slow test.
On top of that, a serial phase ran before any parallel test started.
That phase came from tests that captured the process-global logger or set process env.

## What changes

- Decisions Go makes from tmux listings are pinned as table rows over pure functions or over the scripted tmux fake:
  - window placement, ordering and viewer selection;
  - follow;
  - attach selection and the size-mismatch warning;
  - boot-guard candidacy and Down's listing and stop decisions;
  - hold-op refusals;
  - the log lines these emit.

  New test files: `ownwindowplan_test.go`, `windoworderplan_test.go`, `attachplan_test.go`,
  `bindingsplan_oplock_test.go`, `lifecycleplan_test.go`, `strandplan_test.go`.
- The integration tests keep one test per behaviour only tmux and the OS show:
  - split direction and the resize hook, which leaves a zoomed window zoomed;
  - remain-on-exit;
  - Resume after a server restart;
  - break-pane keeping a pane's process;
  - teardown ending a shell before its command chain runs;
  - key and click dispatch through a real client;
  - status-format expansion;
  - force-killing hangup-immune children;
  - a server reading no operator config.

  They run as fewer broad parallel tests over fewer server boots and client attaches.
  For example, bindings went from four rigs to one, bar from three to one, and `TestBoot_TmuxConf` from seven servers to five.
- No integration test captures the logger any more.
  `reedCLI.watchdogSinkDir` makes the watchdog daemon's durable log sink injectable, and production passes `logger.SetDurableSinkDir` as before.
  The debug-log smoke passes `LYM_REED_DEBUG` to the child process only.
- The long reedcli scenarios are split into independent parallel tests on their own hub copies.
  `TestSmokeLifecycle` became `TestSmokeSessionReconcile` and `TestSmokeAttach`.
  `TestSmokeStateRecovery` became `TestSmokeStaleStateFile` and `TestSmokeOrphanSession`.
  `TestSmokeSwitchDeclinesStencilSeedPass` moved to the tests that start no tmux server, since it starts none.
  `tools/sandbox/SANDBOX-REED-SUITE.md` cites the renamed subtests.
- The one production change in reedengine: `logColdAddAttribution` holds the cold-add Info line that `AddStrandUnless` logged inline.
- The 2026-12-06 remeasure study's preamble and the research index record that its rank 7 and 8 rows were acted on.

Test counts: reedengine has 85 integration and 190 unit tests before, 70 and 209 after;
reedcli has 15 integration and 32 unit tests before, 14 and 33 after.

## Measurements

Each figure is the package's test time from `lym gate test --wait --no-carry --host local --tier <n> ./<pkg> -- -count=1 -v`,
two runs per level, on a machine that other work kept heavily loaded.
The load average at each run is given, because the times follow it closely.

| Package | Level | Before (load ~16–20) | After |
|---|---|---|---|
| `internal/reedengine` | unit | 1.29 s, 0.75 s | 0.45 s (load 21), 0.60 s (load 21) |
| `internal/reedengine` | no tmux server | 0.54 s, 0.47 s | 0.32 s (load 21), 0.30 s (load 21) |
| `internal/reedengine` | integration | 54.3 s, 41.7 s | 11.7 s (load 17), 8.4 s (load 20) |
| `internal/reedcli` | unit | 0.53 s, 0.55 s | 2.72 s (load 21), 0.68 s (load 21) |
| `internal/reedcli` | no tmux server | 2.57 s, 2.65 s | 5.74 s (load 20), 6.53 s (load 17) |
| `internal/reedcli` | integration | 26.7 s, 27.7 s | 7.8 s (load 19), 7.8 s (load 18) |

The After column is the final commit's figures.
reedengine's serial integration phase went from 16.9 s to 1.3 s.
reedcli's no-tmux-server time grew because the switch smoke moved there from the integration tests.
reedcli's first unit run (2.72 s) came at the highest load of the set; its second run took 0.68 s.

## Design decisions

- An assertion was dropped from the integration tests only where an existing or new unit row pins the same decision.
  The wiring that `AddStrandUnless` passes its boot's result to `logColdAddAttribution` is pinned by the serial cold-boot integration test.
- `TestRunButton_StrandNamesTheClickingClientsOwnPane` stays its own parallel test.
  Folded into the prompt test's rig, its `{strand}` read of the main session's client came back empty.
- Three integration tests stay serial, because each sets process-wide state no injection replaces:
  - `TestEnsureSession_BootedTrueOnColdSessionFalseOnWarm` (the scrub probe variable);
  - `TestBoot_ReadsNoOperatorConfigAndStartsNonLoginPanes` (`HOME`, which the server inherits);
  - `TestProbeCapability_LeavesTheHubSocketAndNoProbeSocketBehind` (the shared socket directory).

## To check by hand

- reedcli's integration time against the 15 s target.
  The final commit's two runs read 7.8 s at loads 19 and 18, but earlier runs of the same code read 19.6 s
  and 22.9 s (the latter at load 22), with the load above 20 for both.
  The time swings with load alone, so the 15 s target holds on a machine below load 20 and is missed above it.
  Re-run the integration level of `./internal/reedcli` on a quiet machine to confirm it.

## Merge danger

**Door:** two-way
**Blast radius:** reed
