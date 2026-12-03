# Trial: lym-csharp gate tier on the farm against a local run

`farm-dotnet-live-trial` · Note · research, farm, dotnet

Depends on: [`farm-language-seam`](design-farm-language-seam.md)

## Seen (2026-12-03)

The OSL46 hubs are .NET repositories with NuGet packages, and `farm-language-seam` was built so they can use a farm.
No real .NET hub has yet run a gate tier on the farm.

## Idea

A trial, run as darn with profile `docs`:
the `lym-csharp` hub on neve runs one of its gate tiers on Septim's farm and the same tier locally.
The report gives, per side, the wall time, the time spent sending packages, the restore and build times and the test results,
and says whether the farm's results match the local ones.
Its outcome decides whether `farm-dotnet-warm-tree` is built.

Run cap: two farm runs (cold cache, then warm) and two local runs of one tier, plus one rerun of a run that fails for a reason outside the trial.
