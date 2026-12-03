## Goal

```markdown
## Idea

Once `farm-dotnet-exec-denied` has landed and Septim's farm server runs the fixed build, time the lym-csharp hub's manual `tier2` from its `dotnet` dir:
`lym gate test --wait --all --no-carry --tier 2 --host farm` twice (cold, then warm), and once with `--host local`.
Add the three figures to `docs/research/farm-dotnet-live-trial.md`.

## Why

`farm-dotnet-warm-tree` is built only if the build time dominates a farm run, and no farm run of a .NET tier has run a test yet.
The timing was dropped from `farm-dotnet-exec-denied`, whose branch cannot time code the installed lym and the farm do not yet run.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Three timed tier2 calls for the trial

Decision: The run makes three timed calls, one at a time in the foreground, from lym-csharp's dotnet directory: lym gate test --wait --all --no-carry --tier 2 --host farm twice (cold, then warm) and once with --host local, and writes the figures into docs/research/farm-dotnet-live-trial.md.

Rationale: The timing is the task's own measurement. The installed lym and lymfarm postdate 7164ad350, and Septim's farm server runs that installed lymfarm build.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
