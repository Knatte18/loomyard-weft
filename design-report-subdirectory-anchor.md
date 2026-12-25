# Reports read the runs of a hub anchored in a subdirectory

`report-subdirectory-anchor` · Task · bug, report, shed · running · Code-Burler-Review

## What was seen

From `docs/research/csharp-run-trial.md`, fault 1, on the sandbox hub `cs`, whose anchor is `dotnet/`, after five landed runs:

- `lym report cost` leaves each run out, with "the usage directory holds no run record".
- `lym report timing` reads 0 runs.
- `lym report landed` marks every run "not landed", with "the tag holds no seed", and `--extract` writes nothing.

The records are there: the archive tag holds `dotnet/_lym/usage/run.json` and `dotnet/_lym/shed/<slug>/seed.json`.
`TreeRunRels` (`internal/shedrun/paths.go`) and `UsageDirRel` (`internal/shedrun/usage.go`) return paths relative to the anchor,
and `internal/reportengine` (`runs.go`, `cost.go`) reads them as paths relative to the tree.

## What to change

- The three reports read the runs of a hub whose anchor is below its repository root, as they read those of a hub anchored at the root.
- Check every other reader of an archive tag's tree for the same mistake, and fix those that have it.
- A test covers a hub anchored in a subdirectory for each of the three reports.
