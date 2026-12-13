# Remove the closed area and the lym area verb from the code

`remove-closed-area` · Task · enhancement, config, slack, shuttle, claude, docs, pattern

Depends on: [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md), [`tented-reed-builders-unrouted`](design-tented-reed-builders-unrouted.md)

Remove the closed area, `lym area`, and every trace of it.
The area was one confinement around a hub's tmux server and every process under it, lym included,
with a supervisor outside answering a fixed set of requests.
The operator dropped it for confining each LLM session and the code lym runs through `shuttle.tenting` (`internal/tenting`),
and it is no longer to exist in the code (operator, 2026-12-13).

## Scope

- Delete `internal/areacli` and `internal/areaengine`, and the `lym area` verb.
- Every other package that imports them keeps working without them.
  A helper still needed outside the area, such as `areaengine.HostProc` or `areaengine.EngineConfigDir`,
  moves to the package that uses it, or to a shared package that fits, under a name that does not say area.
  Code paths that exist only for a process inside an area, such as `areacli.AreaSupervisedFlag` and `areacli.BeamStartFromHost`,
  go with it.
- Remove the `area` config module, its keys such as `area.enabled`, and the per-machine area file and grant list,
  with their loading and registration.
- Remove `docs/area-contract.md`, the README's area paragraph, and every mention in `docs/`, `PATTERN.md`, its background files,
  skills and prompt templates that describes the area as a live feature.
  Research reports under `docs/research/` stay as dated records.
- `shuttle.tenting` and `lym tenter` keep working unchanged.

## Done when

No Go package, verb, config key, skill or doc page names the closed area as something lym has,
and the build and gate pass.
