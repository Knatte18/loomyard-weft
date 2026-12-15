# Stop: seedHaltedRun already sets its autonomy through configengine

No code change.
The requested change is already on main.

## Outdated request

The request: `seedHaltedRun` in `internal/viewcli/hubs_test.go` should stop writing the beam module's config with `hubforge.SeedBoltConfig` and the literal `autonomy: halts`.
It should instead set `dobbyengine.AutonomyKey` to the halts level through `configengine.Set` over `dobbyengine.ConfigSpec()`.

## What overtook it

Commits 28dabdb57 and 87eb95633 already made this change.
`seedHaltedRun` now calls `configengine.Set(fabricengine.ConfigDirs(h.Location), dobbyengine.ConfigSpec(), configengine.LayerDefault, level)`,
with `level` setting `dobbyengine.AutonomyKey` to `beamsetting.AutonomyHalts`.
No `hubforge.SeedBoltConfig` call or `autonomy: halts` literal remains anywhere in `internal/viewcli`.
With nothing left to fix, no test can fail before a fix, so the request closes with no change.

## Design decisions

- Closed with no change, as the recorded decision directs: the change is already on main.

## Merge danger

**Door:** two-way
**Blast radius:** none
