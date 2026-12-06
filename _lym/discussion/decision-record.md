## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): beam start from a host shell runs inside the area through a supervisor verb

Decision: (1) 'lym beam start' is exempt from the area guard on a hub whose area is on; from a host shell it runs area start's code (supervisor spawn or boot) and hands off before any hub read. (2) A new supervisor verb 'beam-start' has the launcher start 'lym beam start [slug|--all]' detached in the named worktree under the hub root, its output in a file under the hub's area directory, and answers with the pid at once, so the launcher's one-at-a-time loop and 2-minute deadline are never held. (3) The host side waits for that pid to end, at most one wake a second, then prints the inside run's envelope from the output file and exits with its result.

Rationale: One verb starts a hub with or without an area only if the host shell shows the same outcome either way; the smaller form leaves the result in a log and the orch pane, which an operator at a host shell does not see.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
