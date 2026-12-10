# One _tenter policy in Bolt for every session, and restarts on a switch

While `shuttle.tenting` is on, every LLM session now reads one tenter policy, `_tenter/` in the hub's Bolt checkout.
Before each launch, a check start of tenter turns a refusal into a stop with the operator's approval as the way forward.
Layers tenter cannot enforce on the machine are reported in the log, to the run's parent and on the strand's status bar button.
A running session follows a change of the switch: once idle, it is resumed inside tenter or outside it, the orch's session included.
The gate's own tenter setup and `_tenter-gate/` are unchanged.

## What changes

- **One config directory.**
  Every session a shuttle runner launches, started, relaunched or opened, and `lym claude run` and `lym claude login` in a hub, get `TENTER_CONFIG_DIR` set to `_tenter/` in the Bolt checkout (`lymdirs.TenterConfigDirName`).
  No worktree, task or role has a policy of its own, and a `_tenter/` in a worktree is never read.
  The runner learns the Bolt checkout from the config it was loaded with (`shuttleengine.Config.BoltDir`, taken from the config directories' board directory).
- **Machine-specific paths as placeholder values.**
  `tenting.ForAgent` passes the worktree root, the Bolt checkout and the worktree's git common directory as `tenter run --set` values for the placeholders `worktree`, `bolt` and `git_common_dir`.
  A value is passed only when `_tenter/grants.yaml` declares that placeholder, so a value fills what the policy names and never adds a grant.
  `tenting.DeclaredPlaceholders` reads the `placeholders` section alone; `PATTERN-sole-parsers` lists it as that section's sole parser.
- **A check start before each launch.**
  `tenting.Confinement.Check` runs `tenter run [--set ...] -- sh -c :` from the pane's working directory with the same config directory.
  A refusal (exit 125, or a shell that cannot run) fails the launch, and no session starts.
  This covers a config not approved, a layer missing since the approval, and a config a Bolt pull changed.
  The error names `TENTER_CONFIG_DIR=<dir> tenter approve` as the operator's way forward.
- **Missing layers.**
  When tenter's `tenter: not enforced: ...` line names layers, the launch logs a warning, sends a `[tenter]` notice through the runner's notifier, and sets a warning on the strand.
  The notifier is the orch mail of the loom, batten, burler and webster runners.
  reed stores the warning (`Strand.Warning`), sets it as the display-only pane option `@lym_warn`, and the status bar draws it on the strand's button as `⚠tenter lacks <layers>`.
- **Restart on a switch change.**
  The runner reads `shuttle.tenting` again at each launch from the layers its config came from, so a long-lived runner launches under the switch's current value.
  The run record keeps whether the session's latest launch ran inside tenter (`RunState.Tented`).
  A waiting run compares that with the switch at most once per half minute, away from a pause and a gated boundary.
  When they differ and the session reads idle, it resumes the session in its strand through the in-run relaunch (`relaunchTenting`).
  The resumed session's first turn says nothing else changed.
  The orch's watcher asks `Runner.TentingChanged` on idle ticks at the same cadence and restarts the orch through its `Resume` restart once the session is idle.
  A failed orch restart ends the watcher with `lym beam start` as the way forward, as the other restarts do.

## Design decisions

- **The check runs a real start.**
  The approval check tenter exports as a Go function probes through the caller's own binary and needs a newer tenter module than the one this repository builds with.
  A start of the standalone `tenter` with an empty shell line reports the same refusal and the same `not enforced` line, at the cost of one extra start per launch.
  A pulled config change is therefore caught at the next launch or restart; a session already running keeps the config it started with.
- **The switch is reread, not the whole config.**
  `Config.tentingNow` resolves the layers again and reads the `tenting` key alone, so the reread runs no validation and logs nothing in a wait loop.
  A config built in code keeps the value it holds.
- **Idle only.**
  Both restart paths probe `SessionIdle` and act only on an idle session, so a turn in progress ends first.
  A busy session is compared again half a minute later.
- **Bolt's git files.**
  Keeping Bolt's `.git/hooks` and `.git/config` read-only is a `read_only` entry the operator writes in `_tenter/`, through the `bolt` placeholder.
  Nothing in this change writes `_tenter/`.
- **File-length entries.**
  `checkResume` moves to `crashresume.go`, `heldTurnEnd` to `hold.go`, `strandAddSpec` to `reed.go` and the orch watcher's `creelFailed` to `creel.go`.
  So `run.go`, `wait.go` and `watcher.go` stay within their file-length entries, which drop to the new lengths.

## Limits

- A session opened with no run record (`Runner.Open`) is not compared, since nothing records how it launched.
- A session that started under tenter before this change has no `Tented` in its record.
  With the switch on, it is restarted once under tenter.
- A restart that tenter refuses ends a waiting run as a strand that died, and ends the orch's watcher; the log carries the approval way forward.

## Check by hand

- No automated test runs tenter for real: the tests check the rendered lines, the placeholder values, the reading of tenter's exit status and output, the status bar option and the restart decisions against fakes.
- On Linux with tenter installed, put a `_tenter/` in a hub's Bolt checkout and leave it unapproved.
  Turn the switch on and start a session: the launch must refuse with `tenter approve` as its way forward.
  Approve it and start again; on a machine missing a layer, the strand's button must show the warning.
- With a session and the orch running unconfined, turn the switch on: each must resume inside tenter once idle, and the other way when it is turned off.

## Merge danger

**Door:** two-way
**Blast radius:** launches

A wrong change stops sessions from starting, or restarts them, while `shuttle.tenting` is on.
With the switch off, the only change on a launch path is a reread of the switch.
