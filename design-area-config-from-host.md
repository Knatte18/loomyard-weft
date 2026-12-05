# lym config area works from a host shell on a stopped area hub

`area-config-from-host` · Note · enhancement, config

Depends on: [`area-enabled-switch`](design-area-enabled-switch.md)

## Seen (orch, 2026-12-05)

`area-enabled-switch` Code-Review F14: on a stopped area hub with the switch on, the area guard refuses `lym config area` from a host shell.
Turning the area off then takes `lym area start`, a write from a pane and `lym area stop`, or removing the area file by hand, against the operator's aim that choosing area or no area is easy.

## Idea

Exempt `lym config area` from the guard over an area hub from a host shell, in `IsExemptCommand` (`internal/areacli/guard.go`), so the switch can be flipped while the hub is stopped.