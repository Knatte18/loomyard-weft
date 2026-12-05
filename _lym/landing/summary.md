# Place the windows an area's supervisor opens

A window the closed area's supervisor opened was recorded but never moved.
The placement child, `lym area place-window`, took its mode from the built-in default of `desktop.window_placement`, which is `off`.
It may read nothing under the hub root, so the machine's own `desktop.window_placement`, kept under the hub, could not turn it on either.
The area's windows now take their placement mode from the area file, which the operator writes outside the hub.

## What changes

- **Area file** (`internal/areaengine/file.go`): a new key `window_placement`, one of `off`, `same` or `next`.
  `File.PlacementMode` answers `same` when the key is absent.
  `LoadFile` refuses any other value, naming the key and the modes it takes.
- **Supervisor** (`internal/areacli/inside.go`, `hostexits.go`): the supervisor reads the mode from the area file when it starts.
  The window function passes it to the placement child as `--placement <mode>`.
- **Placement child** (`internal/areacli/placewindow.go`): `place-window` takes the required `--placement` flag and places with that mode.
  Its log names the area file's `window_placement` as the mode's source.
  It no longer reads the desktop template.
- **Docs**: the `areacli` and `areaengine` package docs and the area entry of `docs/overview.md` describe the key.
  The overview also says how the placement is checked by hand on a live KDE Plasma 6 Wayland session.

## Design decisions

- The mode comes from the area file, not the hub's desktop config.
  The area writes everything under the hub root, and the placement child runs on the host, so it reads nothing there.
  The area file lives in the user's lym config directory, outside every grant the area holds.
- The default is `same` rather than `off`, so a window placed through the area moves unless the operator turns placement off.
  An area's window is placed as a prime window with no parent.
  So `same` and `next` both place it on its remembered home, or else on the current desktop.
  The key still takes all three modes, so the area file is validated against the same list as `desktop.window_placement`.
- The supervisor reads the mode once, at start, as it does every other key of the area file.
  A changed `window_placement` takes effect at the next `lym area start` that boots a new supervisor.
- The checks that need a live Konsole and KDE session stay manual.
  The overview names the steps: start the area from a host Konsole, run `lym reed window <worktree>` from a pane of the hub's server,
  and read the placement's log in the area state directory's `logs` directory.

## Tests

- `areaengine.TestFile`: the round trip carries `window_placement`.
  An unknown mode is refused, an absent key places with `same`, and `off` is kept.
- `areacli.TestHostWindow`: the placement child's arguments end in `--placement` and the mode the supervisor was given.

## Merge danger

**Door:** two-way
**Blast radius:** area
