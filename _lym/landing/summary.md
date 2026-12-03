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
  which prints the level the orch itself reads through `hubgeom.Autonomy`.
  A click runs the hidden `lym beam autonomy-step`.
  The click steps off to on, on to full and full back to off, writing through a `lym config beam --set autonomy=<level>` child, as a hand edit would.
  It then shows the new level, or the failure, on the clicking client's bar.
  Reed pins the click line and the state line as two new server-global options, set and unset beside the Slack lines.
  A task's session holds an empty orch directory, so its state job prints nothing and no toggle is drawn.
- **Injectable polls in `reedengine`.**
  The boot loop's poll (100 ms) and the capability probe's socket poll (50 ms) become `Engine` fields.
  Production keeps both values, and the real-server tests run with 10 ms polls and a 3 s reap timeout.
- **`reedengine` tests.**
  - The real-tmux tests of attach window selection, the multi-client warning, the build-stamp re-pin, shell-window moves,
    name repair, strand bindings, strand-window resolution, generation adoption and follow selection
    move their rows to tier-0 tests over the fake tmux.
    Each keeps one or a few real steps for what only tmux answers.
  - The client-attached, switch, end-session and generation tests run as ordered steps over one session or server.
  - The revive subtests, each on its own server, run in parallel.
  - The `tmux.conf` boot test merges rows whose config lines do not conflict, so about 7 servers boot in place of 11.
- **`reedcli` tests.**
  - The three teardown checks run over one hub's up/down cycles, each cycle asserting all three.
  - Redundant lifecycle, Selvage and warm-path steps merge into the step that asserts the most.
  - The watchdog steps wait on discovery listings instead of sleeping a fixed 7 s and 1 s.
  - Placement and retile share one hub, and the end-pair-processes subtests one pair.
  - The `--if-absent` without `--cmd` refusal becomes a tier-0 subtest.

## Measurements

Each run was `lym gate test --host local --tier 2 --no-carry ./internal/<package> -- -count=1` on one machine.
The load average was 20 to 34 on both sides.
A figure is the package's `ok` line.
The before side ran on `062712a75`, and the after side on `a51f2f2b7`.

| Package | Before | Before median | After | After median |
|---|---|---|---|---|
| `internal/reedengine` | 30.6, 29.1, 42.0 s | 30.6 s | 20.8, 28.0, 31.5 s | 28.0 s |
| `internal/reedcli` | 39.8, 37.0, 41.6 s | 39.8 s | 36.4, 28.3, 28.2 s | 28.3 s |

`reedengine`'s figure is held by three serial flows: `TestOwnWindow_RealTmux` (about 18 s), `TestWindowOrder_RealTmux` (about 16 s) and `TestGuardBootSessionLocked` (about 12 s).
No wait was found in `TestGuardBootSessionLocked`'s path.
Every run on both sides stayed under the default per-package budget of 60 s,
so neither package needs its own budget exemption.

## Behaviours the deleted tests pinned that nothing still reaches

- The watchdog reap step no longer checks on a real server that an orphan session stays live before its gone-cycle count;
  `TestPlanReapCycle` pins that rule at tier 0.
- A cold `add` over an unreadable state file no longer checks its error wording; the status wording stays pinned in the state-recovery flow.
- The name-repair row for a strand in its own window; the paste addresses a pane id, so the window does not change it.

## Merge danger

**Door:** two-way
**Blast radius:** reed
