# Place the windows an area's supervisor opens

`lym area place-window` recorded a window the supervisor opened without moving it.
The child placed with the built-in desktop default, `window_placement: off`, while the area's design says the placement child moves the window.

The area file now carries a `window_placement` key, `off`, `same` or `next`, and the supervisor places its windows with it.
An absent key means `same`, so a window opens on its remembered home or else the current desktop.
A window the supervisor opens has no parent window, so `same` and `next` place it alike.
A value other than the three modes makes `LoadFile` refuse the file, naming the key.

## Changes

- `internal/areaengine`: `File` gains `WindowPlacement`, `PlacementMode()` resolves the default, and `WindowPlacementKey` names the key.
- `internal/areacli`: `supervise` reads the mode from the area file once, when the supervisor starts, and hands it to the window function.
  The window function passes it to the hidden `place-window` child through a new `--placement` flag.
  The child builds its request from that flag and no longer reads the built-in `desktophook` defaults.
  The placement log names the area file as the mode's source.
- `docs/overview.md` and the package docs describe the key and the manual check.

## Design decisions

- The mode travels as a flag and not through a config read in the child, because the child reads nothing under the hub.
- `--placement` is optional and defaults to `same`.
  A supervisor started before this change still calls `place-window` without the flag, and its windows now place instead of staying put.
- The supervisor reads the key at start, so an edit of the area file reaches the windows only after the supervisor restarts.

## To check by hand

The placement needs a live KDE Plasma 6 Wayland session and is not automated.
With the area started from a host Konsole, run `lym reed window <worktree-dir>` from a pane of the hub's server.
The window should open on the planned desktop and move into its first free tile.
The placement log in the `logs` directory of the area state directory should name the mode, the area file as its source and the desktop chosen.

Also check these two points:

- `internal/areacli/placewindow.go`, `hostPlacementRequest`: the request's `Mode` and `ModeOf` both come from the `--placement` flag, so no other source can override it.
  `TestHostWindow` pins this.
- This description's door below: a revert of the landing commit restores the old `off` behavior at once.
  An area file that gained a `window_placement` key before the revert would fail the older `LoadFile`, which refuses an unknown key, so remove the key first.

## Merge danger

**Door:** two-way
**Blast radius:** areaengine

The radius is `areaengine` and not `areacli` alone:
`LoadFile` now refuses an unknown `window_placement`, so every caller that loads the area file can refuse it, not only the supervisor.
