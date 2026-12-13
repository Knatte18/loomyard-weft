# Refuse a sandbox-permitted run's write of a hub's creel config

A run session may write the hub-wide config of a hub its own hub lists in `creel.sandbox_hubs`.
Until now that permit covered every module, `creel` included.
An owner run could so add its own hub to the sandbox's `creel.sandbox_hubs` or `creel.trusted_hubs`.
Through the sandbox's runs it then gained the hub-wide config and task-creation writes its own hub refuses it.
This change closes that gap: a run that writes a hub only through the sandbox permit is refused a write of that hub's `creel` module.

## What changes

- The hub-wide write guard in `internal/configcli` now takes the name of the module written.
  `hubWriteRefusal` refuses a `creel` write from a task session that passed only through the sandbox permit.
  Its message names `creel.sandbox_hubs` and `creel.trusted_hubs` and the way forward: the operator or the hub orch writes from the prime worktree.
  Every other module keeps the permit, and the operator and the hub orch, whose names carry no slug, are unaffected.
- `editOne` and `setModule` pass their module to the guard for both the default and the machine layer.
- `lym config preset` checks the guard for each module of the preset before it writes any, so a refusal of a later module leaves no earlier one written.
- `lym config reconcile --layer default` passes an empty module.
  A reconcile brings every file to its template and sets no value its caller chooses, so it cannot add a hub to either list.
- `internal/creelconfig` exports its module name (`Module`) and `TrustedHubsKey` so the guard and its message name them from constants.
- The package docs of `configcli` and `sandboxhub`, the `SandboxHubs` field comment and `docs/overview.md` state the exception.

## Design decisions

- The refusal sits in `configcli`'s guard, not in `sandboxhub.Permits`.
  The permit also governs task creation on the sandbox's board, which stays allowed; only the config write of one module needs the narrower rule.
- The whole `creel` module is refused rather than its two list keys.
  `creel.tented_slack_daily_bytes` is a confinement setting a run has no more business widening than the lists, and an editor save writes the whole file, which a per-key check cannot judge.
- As before, the guard reads the strand name the caller passes: it stops a mistaken write, not a determined agent.

## Tests

- `TestDispatchLayers` gains a row: a `creel` default-layer set from a sandbox-permitted run in the prime is refused, names `creel.trusted_hubs` and leaves the hub file unchanged.
  The existing rows now drive `hubWriteRefusal` with the module that `dispatch` hands the guard, through one shared helper.
- `TestApplyPreset` gains a row where the guard refuses only the preset's last module, and no module is committed.

## Merge danger

**Door:** two-way
**Blast radius:** config
