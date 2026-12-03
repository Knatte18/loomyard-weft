# Time a .NET tier on the farm against a local run

`farm-dotnet-timing` · Task · research, farm, dotnet · draft

Depends on: [`farm-dotnet-exec-denied`](design-farm-dotnet-exec-denied.md)

## Idea

Once `farm-dotnet-exec-denied` has landed and Septim's farm server runs the fixed build, time the lym-csharp hub's manual `tier2` from its `dotnet` dir:
`lym gate test --wait --all --no-carry --tier 2 --host farm` twice (cold, then warm), and once with `--host local`.
Add the three figures to `docs/research/farm-dotnet-live-trial.md`.

## Why

`farm-dotnet-warm-tree` is built only if the build time dominates a farm run, and no farm run of a .NET tier has run a test yet.
The timing was dropped from `farm-dotnet-exec-denied`, whose branch cannot time code the installed lym and the farm do not yet run.
