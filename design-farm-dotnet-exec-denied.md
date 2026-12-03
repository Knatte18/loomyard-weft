# dotnet does not start on the farm: Permission denied

`farm-dotnet-exec-denied` · Task · bug, farm, dotnet · running · Code-Burler-Review

## Seen (2026-12-03, farm-dotnet-live-trial, a534af435)

A self-building .NET tier of the lym-csharp hub, sent to Septim's farm, ended at once with exit 127 and `sh: 1: dotnet: Permission denied`, cold and warm alike.
The tree and the NuGet packages arrived; the failure is in starting the .NET host the hub's listener sent.
The report is `docs/research/farm-dotnet-live-trial.md`.

## Idea

Find why the runner cannot execute the sent .NET distribution, such as a lost execute bit on unpack, a noexec mount of the RAM root or the runner's filter, and fix it,
with a tier2 test that runs a .NET tier through a farm server.

## Measure once it runs

Septim is on (2026-12-03). Once a .NET tier runs on the farm, time one cold and one warm farm run of the lym-csharp hub's manual `tier2` against one local run,
and add the figures to `docs/research/farm-dotnet-live-trial.md`.
`farm-dotnet-warm-tree` is decided on those figures: it is built only if the build time dominates.
