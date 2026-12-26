# Keep a dev build away from the desktop launchers

A dev build that started one hub rewrote every desktop launcher of the machine to its own binary:
each live hub's, the all-hubs one and the Claude accounts'.
A later click on another hub's launcher then started that hub with the dev build.

A dev build, as `buildinfo.IsDev` tells, now writes, rewrites and removes no desktop launcher.
What stands on the desktop stays as the installed lym wrote it.

- A dobby start and a catch-up leave the launchers alone and log the reason at Debug.
- `lym machine start`, `lym claude account register` and `lym claude account unregister` do the rest of their work.
  They carry a warning that a dev build leaves the launchers as they stand,
  and that `lym machine start` with the installed lym brings them up to date.

## Design decisions

- The decision stands in `desktoplauncher.Locate`, which every caller already goes through to get a `Desktop`.
  It returns the new `ErrDevBuild`, and each caller takes the path it had for a machine with no desktop.
  The `Desktop` methods do not ask which build runs, and the package doc says to get a `Desktop` from `Locate`.
- An unstamped build, such as a plain `go build`, is not a dev build by `buildinfo.IsDev` and still keeps the launchers.
- An account unregistered under a dev build keeps its launcher until the installed lym next runs `lym machine start`.
- Two warnings are reworded so that they are true for a dev build too, and an installed lym prints them on a machine with no desktop.
  `lym machine start` now says "no desktop launcher is added or removed", and `unregister` "no desktop launcher is removed",
  where both said "no desktop launcher is kept".
  Nothing else changes for an installed build.

## Tests

The cases extend existing tests, with no new test function or file.
`TestRun_StartAddsTheDesktopLauncherOfAWorktreeOwnedHere` covers a dev build that starts a hub beside another hub's launcher.
That test function no longer runs in parallel, since its dev build row stamps the process-global build channel.

## Merge danger

**Door:** two-way
**Blast radius:** launchers
