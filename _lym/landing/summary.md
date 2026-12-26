# Keep a dev build away from the desktop launchers

A dev build of lym that started one hub rewrote every desktop launcher of the machine to its own binary.
A later click on another hub's launcher then started that hub with the dev build,
which could write config there that the installed lym refuses.

A dev build now writes, rewrites and removes no desktop launcher: hub, all-hubs or Claude account.

- `lym machine start`, `lym claude account register` and `unregister` do the rest of their work
  and warn that the launchers are left as they stand.
- The hub's background process does the same without a warning, and logs the cause at debug level.

The installed build keeps its launchers as before.
Two warnings for a failed desktop lookup are reworded for every build:
`lym machine start` now says no launcher is added or removed, and `unregister` says no launcher is removed.

## Design

The decision stands in `desktoplauncher.Locate`, which returns `ErrDevBuild` to a dev build.
The `Desktop` methods do not check the build, so a new caller must get its `Desktop` from `Locate`.

A dev build is what `buildinfo.IsDev` reports: one stamped by `tools/deploy -dev`.
An unstamped binary, from `go build` or `go install`, still writes launchers.

## To check by hand

Launchers that a dev build already rewrote stay as they are until `lym machine start` runs with the installed lym.

## Merge danger

**Door:** two-way
**Blast radius:** desktoplauncher
