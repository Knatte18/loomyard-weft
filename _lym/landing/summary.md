# farmlisten: send the lowest version each NuGet dependency admits

A .NET run on the farm restores offline from the packages the hub sends.
Its test projects failed that restore with `NU1301`, because a package they need was not among those sent.

The diagnosis, not yet confirmed by a farm run, is how NuGet resolves a version range without a lock file.
It reads the package at the range's lowest version while it resolves, even when a higher version wins.
`project.assets.json` records only the winning version in its libraries, so the lowest bound was never sent.
No record names the package the failed restore missed.

`worktreePackages` in `internal/farmlisten/dependencies.go` now also reads each assets file's `targets`.
When no `packages.lock.json` lies beside the project,
it adds, for each package dependency in them, the lowest version the range admits, through the new `minimumVersion`.
A range with an exclusive or absent lower bound, or a floating version, adds nothing.
`internal/farmlisten/doc.go` and the doc comments state the rule.

## Design decisions

- **Which ranges count.** A bare version and the first bound of a `[a, b)` range are lowest versions.
  A range with an exclusive or absent lower bound, and a floating version such as `1.*`, name no version and add nothing.
- **Lock files win.**
  A project with a `packages.lock.json` beside it is taken to restore the locked versions, so its assets file adds no lower bounds.
  That assumption is not shown by a run.
- **Referenced projects are not packages.**
  A dependency entry names a package and a referenced project alike, as a bare version.
  Per target, an id that a project library of that target carries is skipped.
  An id may be a project in one target and a package in another, so the check is per target.
- Names that differ in case only stay one package, as before.

## To check by hand

- No tier2 `--host farm` run on lym-csharp was made.
  The restore-offline-and-pass proof is still open.
- The lowest-bound read for referenced projects: confirm that no referenced project id is sent as a package on a multi-target solution.
- The skip for projects with a lock file: confirm that a restore from a valid lock file never fetches an eclipsed lower bound,
  so the skipped bounds leave its farm restore short of nothing.
- The choice of which ranges name a version, above: confirm that dropping exclusive and floating ranges leaves no restore short.

## Merge danger

**Door:** two-way
**Blast radius:** farmlisten
