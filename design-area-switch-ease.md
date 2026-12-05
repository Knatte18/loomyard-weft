# Choosing area or no area is easy: one start verb, a host-shell switch and a warning

`area-switch-ease` · Task · feature, reed, config · draft

Depends on: [`area-enabled-switch`](design-area-enabled-switch.md), [`area-session-folders`](design-area-session-folders.md), [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md)

## Seen (orch, 2026-12-05)

The operator's aim for `area.enabled` is that choosing area or no area is easy.
`area-enabled-switch`'s Code-Review left three places where it is not:

- With the switch on, `lym beam start` from a host shell refuses and names `lym area start` and `lym reed attach`,
  so starting an area hub takes other verbs than starting a hub without one.
- On a stopped area hub with the switch on, the area guard refuses `lym config area` from a host shell.
  Turning the area off then takes `lym area start`, a write from a pane and `lym area stop`, or removing the area file by hand.
- A hub that ran with an area file runs with no area from its next start while the switch is off, the default,
  and nothing tells the operator that the confinement is gone.

## Decision (orch under full autonomy, 2026-12-05)

- `lym beam start` from a host shell over a hub whose switch is on starts the area as `lym area start` does
  and boots the hub through the supervisor, so one verb starts a hub with or without an area.
- `lym config area` is exempt from the area guard from a host shell (`IsExemptCommand` in `internal/areacli/guard.go`),
  so the switch can be flipped while the hub is stopped.
- When `areaBoot` (`internal/hubgeom/areaboot.go`) finds an area file with the switch off,
  it logs a warning through `internal/logger` naming the area file and `lym config area --set enabled=true`.
