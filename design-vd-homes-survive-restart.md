# Each beam keeps its own virtual desktop across a machine restart, and start all hubs puts every window back

`vd-homes-survive-restart` · Note · enhancement, desktop, termwindow

## Seen (operator, 2026-11-30)

Each beam of a project has its own virtual desktop (VD) from the start.
OSL-1046 cannot resume from hibernate or sleep, so the operator restarts it every time.
`lym machine start` ("start all hubs") would bring everything back, but today every window lands on the same desktop.

In code, `internal/kwinplace/places.go` keeps each worktree's `Home` desktop in `<BoltDir>/.lym/window-places/places.json`, keyed by KWin desktop id.
A home whose desktop id no longer exists is dropped (`flow.go:430`, `places.go:230-232`); nothing checks or recreates the ids after a reboot.
`openWindows` in `internal/machinecli/start.go:345-386` opens one window per prime and beam and places each, but never creates or reassigns desktops.
The machine default `desktop.window_placement` is `off`, which leaves every window where KWin opens it.

## Operator decision (2026-11-30)

Which VD each beam has must be remembered across shutdown and restart.

## Idea

- Remember each worktree's desktop by a key that survives a reboot, such as its position or its name, not only KWin's id.
- On `lym machine start`, create missing desktops and place every prime, beam and run window on its remembered desktop.
