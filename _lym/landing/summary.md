# Place Konsole windows on KDE Plasma 6 desktops and tiling zones

On KDE Plasma 6, the terminal windows `lym reed window` and `lym machine start` open can now land
on a chosen virtual desktop and in a zone of that desktop's KWin tiling grid.
Under `same` or `next`, a window opened again goes back to its remembered home desktop and order there.
A window that overflowed because its home was full keeps that home.
VS Code windows are not placed.

## Behaviour

Placement applies when the opening process has `KDE_SESSION_VERSION=6`, `XDG_CURRENT_DESKTOP` naming `KDE`
and `XDG_SESSION_TYPE=wayland`, the launcher is Konsole, and `qdbus6`, `journalctl` and `kscreen-doctor` are on `PATH`.
Otherwise a window opens as before.
A reed tmux server started without those variables, such as one started over SSH, therefore places nothing.

When the checks pass, **even with the default mode `off`**:

- Konsole starts with `--separate`, and a detached, hidden `lym reed place-window` process takes the window over.
  `lym reed window` starts no such process for a directory outside a hub's worktrees, or when the start fails.
  It then runs `desktop.window_command` itself after `window_wait_ms`, where the directory has config naming one.
- That process queries KWin and records where the window is.
  Under `off` it moves nothing.
- It then runs `desktop.window_command` without the `window_wait_ms` sleep.
  A process ended by SIGTERM runs no command and ends one already running.
- `lym machine start`'s windows therefore now run `desktop.window_command`, which they never did.

A placement failure, timeout or unsupported KWin is a logged warning, and the open still succeeds.

New config:

- `desktop.window_placement`: `off` (default), `same` or `next`, per machine.
- `beam.window_placement`: `""` (default, use the machine's value), `off`, `same` or `next`,
  per task through `run_settings` or per beam.
- `desktop.tiling.min_tile_width` (500) and `desktop.tiling.min_tile_height` (600), per machine.

A project that is not a beam has no setting of its own.

## Where a window goes

- The tiling screen is the enabled output with the lowest `kscreen-doctor` priority, and the window is moved onto it.
- A window with a remembered home desktop goes back there.
  Otherwise `same` starts at the parent orch window's desktop and `next` at the one after it.
  The prime's own window starts at the current desktop.
- A window without a home waits up to 180 s for its parent's place.
  After that it is placed from the current desktop and takes no home, so its next placement counts from the parent again.
  A parent whose window was never recorded, such as one opened by hand,
  therefore holds the child's placement and its `desktop.window_command` for the whole wait.
- A desktop holds at most `floor(width / min_tile_width)` columns (capped at 5)
  times `floor(height / min_tile_height)` rows (capped at 2).
  A full desktop passes the window to the next one, and no desktop is created.
  Only desktops from the start desktop to the last are tried; with none of them free,
  the window stays where KWin opened it, even if an earlier desktop has room.
  Under `next`, a parent on the last desktop leaves none to try.
- The grid is one row until the columns run out, then two rows.
  **It replaces the target desktop's existing tile layout**, and every counted window there is snapped into it,
  whether `lym` opened it or not.
- A window in a zone that runs under a panel stays tiled, and KWin keeps it inside the work area.
- A screen change moves nothing until the next placement.

## Design

- `internal/kwinplace` is the only code that reaches KWin and kscreen.
  The planner is pure.
- A KWin script returns nothing, so each run logs marker lines with a run id that are read back from the user journal.
- KWin can hand a new script a still-loaded script's id, so script runs are serialized by a per-user lock
  and a leftover script is unloaded before the next load.
  Placement fails while it stays loaded; each run retries the unload, and the error names the command to do it by hand.
  Scripts that `lym` does not own can still collide.
- A second per-user lock serializes placements across hubs.
  Waiting for the window (10 s) and for the parent's place (180 s) happens outside it.
- A window is matched by process id, resource class `org.kde.konsole` and title together.
- Remembered places are a never-tracked per-hub cache under the Bolt checkout's `.lym`.
  A window moved by hand gets a new home at the hub's next placement that sees it.
- The real-desktop contract tests are `tier3` tests, run by hand only;
  the docs and `PATTERN-test-speed` now say `tier3` also covers desktop sessions.

## KWin facts observed

On Neve (Plasma and KWin 6.6.6, Wayland, 2026-11-28), with DP-2 and HDMI-A-1 enabled and eDP-1 disabled.
The recordings are under `internal/kwinplace/testdata/recordings`, except the clamp probe's, which is not committed.

These hold:

- `kscreen-doctor` and KWin name the outputs alike.
- `rootTile` differs between two desktops of one output.
- On a desktop that is not current, `split`, `relativeGeometry` and `manage` build and fill one-row and two-row grids,
  and leaf tiles read with their geometry, padding and windows.
- `clientArea` reads on a desktop that is not current: 2560x1368 on DP-2 under its bottom panel, while tiles reach 1440.
- Setting `desktops` and calling `sendClientToScreen` moves a window from HDMI-A-1 to DP-2.
- A Konsole window's resource class is `org.kde.konsole`.
- A script unloaded right after `run` still logs its end marker and then reads as not loaded.
  Loading a loaded plugin name answers -1.
- An unknown output name logs `no-output` and the end marker.

Also seen:

- A disabled output keeps a priority (eDP-1 read 1, as DP-2 did), so only enabled outputs are ranked.
- A tiled window stayed above the panel, while a released one took a set position but not a set size.
- A frame read right after a placement can lag.

Still open: the operator has seen KWin move windows between virtual desktops on its own with two screens.
No window other than the probe's own moved during the one-row run or the read-only probe.

## To check by hand

- Run a placement end to end on a live desktop: `lym reed window` and `lym machine start` under `same` and `next`,
  including a reopen that returns to its home.
  No such run is recorded.
- Run the `TestContract_` tests in `internal/kwinplace`.
  They have not been run in their current form, and the apply one replaces a non-current desktop's grid.
- The apply recordings predate the last changes to `apply.js`.
  Check that a one-row grid of 3 to 5 columns comes out even, now that its widths are set twice.
- `internal/machinecli/start_test.go` (`newStartDeps`): the tests still hand-write stand-ins for `kwinplace.Spawn`
  and for `kwinplace.OpenWindow`'s answer, which `PATTERN-test-stand-ins` forbids.
  This is unfixed; decide whether to accept it or drive the real functions.
- `internal/kwinplace/contract_test.go`: fields `lym` reads were left uncompared with the recordings,
  against `PATTERN-test-stand-ins`.
  The read-only test now compares them; the apply test still compares line kinds, not field names.
- `internal/kwinplace/runner_test.go`: `recordedExec` answering `isScriptLoaded` with a hand-written failure
  was found against `PATTERN-test-stand-ins`.
  The diff fails it through the runner's own timeout instead; confirm that is enough.
- `internal/reedcli/window_test.go`: a raw `os.Getwd` in the relative-directory row was found
  against `PATTERN-cwd-resolution`.
  The diff uses `lymcwd.Getwd`; confirm that is enough.

## Merge danger

**Door:** two-way
**Blast radius:** desktop
