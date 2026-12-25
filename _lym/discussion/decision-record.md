## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - retro-script-reads-tag-records-at-tree-root (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-52495d -->
- Ruled by parent on 2026-12-25: keep the fabricengine change and its tests as they are: the tier1 CPU finding of round 1's gate is host noise, since a Windows rule holds the farm to 16 of its 32 CPUs
<!-- /lym:ruling parent-52495d -->
