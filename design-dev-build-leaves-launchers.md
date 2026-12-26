# Keep a dev build away from the desktop launchers

`dev-build-leaves-launchers` · Task · bug, desktop, dobby · running · Code-Burler-Review

## Seen

On 2026-12-26 a trial ran one sandbox hub on a dev build.
When that build started the hub, it rewrote every desktop launcher of the machine to its own binary:
each hub's, the all-hubs one and the Claude accounts'.

A later click on another hub's launcher therefore started that hub with the dev build.
It reconciled the hub's config, seeded its stencils and specs, and wrote a `beam.autonomy` value the installed lym refuses.
`lym beam status` and `lym beam autonomy` then failed in that hub.

## Cause

`Desktop.Add` and `Desktop.AddAccount` in `internal/desktoplauncher` write the path of the binary that runs them,
and `Add` rewrites the launcher of every other live hub too.
Their callers in `internal/dobbyengine/launcher.go`, `internal/machinecli/start.go` and `internal/claudecli/machine.go` never ask which build is running.

## Wanted

- A dev build, as `buildinfo.IsDev` tells, writes, rewrites and removes no desktop launcher, from any of those callers.
  What stands on the desktop stays as the installed lym wrote it.
- A verb whose result names what it did with a launcher says that a dev build leaves the launchers alone.
- The decision stands in one place, not once per caller.
- The installed build's behaviour is unchanged.

## Tests

Extend the existing tests of these packages rather than adding new files.
Cover a dev build that starts a hub while other hubs' launchers stand.
Keep the packages' `doc.go` files and the help texts of `lym machine start` and `lym claude account register` true.
