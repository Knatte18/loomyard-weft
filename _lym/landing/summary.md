# Reed: autonomy toggle on the status bar, and fewer, broader reed tests

Reed's status bar gets a button that shows and steps `beam.autonomy`, so the operator can set full autonomy with one click.
The tests of `internal/reedengine` and `internal/reedcli` are also cut to fewer tests.
Tier-2 tests whose rules tier-0 tests already pin become tier-0 rows,
tests that each started a tmux server or hub share one,
and the waits the slowest flows sat out become injectable.

## What changes

- **Autonomy toggle.**
  Line 3 of the bar draws `auto off`, `auto on` or `auto full` after the away toggle, in the prime's and a beam's sessions only.
  It is lit green at on and red at full.
  It reads its level from a `#()` state job running the hidden `lym beam autonomy-bar --dir <orch dir>`,
  which prints the level the orch itself reads, through the new `hubgeom.AutonomyQuietly`.
  A click runs the hidden `lym beam autonomy-step`.
  The click steps off to on, on to full and full back to off, writing through a `lym config beam --set autonomy=<level>` child, as a hand edit would.
  It then shows the new level and the worktree's name, or the failure, on the clicking client's bar.
  A click whose change into the orch directory fails ends before the verb,
  clicks in one worktree take their steps one at a time,
  a local override that wins over the write is reported as a failure naming the unset command,
  and a level that cannot be read back is reported as a failure too.
  A level that cannot be read draws no toggle.
  Reed pins the click line and the state line as two new server-global options, set and unset beside the Slack lines.
  A task's session holds an empty orch directory, so its state job prints nothing and no toggle is drawn.
  `docs/overview.md` names the two verbs and the toggle.
- **Injectable polls in `reedengine`.**
  The boot loop's poll (100 ms) and the capability probe's socket poll (50 ms) become `Engine` fields.
  Production keeps both values, and the real-server tests run with 10 ms polls and a 3 s reap timeout.
- **`reedengine` tests.**
  - The decisions behind attach window selection, the multi-client warning, shell-window moves, name repair,
    strand bindings and follow selection are table rows at tier 0 over parsed values.
    The clients of another size, the strands due a session name check and a follow listing's panes
    become pure functions for it.
  - What tmux answers for those, and for the build-stamp re-pin, strand-window resolution and generation adoption,
    is asked of a real server in fewer steps over shared sessions.
    Tier-0 rows over the fake tmux keep the failures a real tmux cannot be driven into.
  - The client-attached, switch, end-session and generation tests run as ordered steps over one session or server.
  - The revive subtests, each on its own server, run in parallel.
  - The `tmux.conf` boot test merges rows whose config lines do not conflict, so about 7 servers boot in place of 11.
- **`reedcli` tests.**
  - The three teardown checks run over one hub's up/down cycles, each cycle asserting all three.
  - Redundant lifecycle, Selvage and warm-path steps merge into the step that asserts the most.
  - The watchdog steps wait on discovery listings instead of sleeping a fixed 7 s and 1 s.
  - Placement and retile share one hub, and the end-pair-processes subtests one pair.
  - The `--if-absent` without `--cmd` refusal becomes a tier-0 subtest.
- **Recordings.**
  The `internal/testkit/tmuxrec` session recordings are re-recorded so they carry the autonomy toggle's options.

## Measurements

Each run was `lym gate test --host local --tier 2 --no-carry ./internal/<package> -- -count=1` on one machine.
Nearly all of these packages' tests are tier-2 tmux tests, so the tier-2 time is the one that moves.
A figure is the package's `ok` line.
The before side ran on `062712a75`, the after side on `a51f2f2b7`, and the check run on `fbdffc4c7`.
The before side is taken at `062712a75` and not at `8808bc6de`, the commit that adds the autonomy toggle,
because `17021a0ea` and `062712a75` change only the pin counts and click recorders of three `reedengine` test files
(`attach_test.go`, `bindings_integration_test.go`, `windowsize_test.go`),
so `062712a75` is the toggle with tests that match it.
No rerun was taken for either package on either side: each side is its first three runs.

| Package | Before | Before median | After | After median | Check run |
|---|---|---|---|---|---|
| `internal/reedengine` | 30.6, 29.1, 42.0 s | 30.6 s | 20.8, 28.0, 31.5 s | 28.0 s | 49.2 s |
| `internal/reedcli` | 39.8, 37.0, 41.6 s | 39.8 s | 36.4, 28.3, 28.2 s | 28.3 s | 37.8 s |

`reedengine`'s remaining time sits in three serial flows: `TestOwnWindow_RealTmux`, `TestWindowOrder_RealTmux` and `TestGuardBootSessionLocked`.

## To check by hand

- Remove the `package_budget_exempt` rows of `internal/reedengine` and `internal/reedcli` from the hub's `gate.yaml`; this change does not edit it.
  The highest run of `internal/reedengine` was 49.2 s and of `internal/reedcli` 41.6 s,
  both under the default per-package budget of 60 s.
- The before-side figures were measured at `062712a75`, the first commit after `8808bc6de` whose tests match the toggle;
  the reason is under Measurements, and the tests at `8808bc6de` were not run to confirm they failed there.

## Behaviours the deleted tests pinned that nothing still reaches

- The watchdog reap step no longer checks on a real server that an orphan session stays live before its gone-cycle count;
  `TestPlanReapCycle` pins that rule at tier 0.
- `TestSwitchClient_StepsAClientFromItsOwnSessionInIDOrderAndWraps` no longer steps backward from the third session to the second;
  the backward step that wraps stays.
- The name-repair row for a strand in its own window; the paste addresses a pane id, so the window does not change it.

## Merge danger

The radius is reed, which the toggle and the test cuts change.
A mistake also reaches the hidden `lym beam` verbs the toggle runs, the `hubgeom` autonomy reader, and the `tmuxrec` recordings.
Those stay inside what a click on the toggle and reed's own tests exercise.

**Door:** two-way
**Blast radius:** reed
