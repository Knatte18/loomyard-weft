# A shared_build tier runs on the farm

`farm-shared-build-tier` · Task · enhancement, gate, farm

Depends on: [`farm-dotnet-timing`](design-farm-dotnet-timing.md), [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md), [`stays-local-claim-and-test`](design-stays-local-claim-and-test.md)

## Seen (2026-12-03)

`farm-host-silent-local` (`3a2f0a419`) made a call that asks for the farm print why a `shared_build` tier stays local, but a `shared_build` tier still never runs on the farm.
A .NET hub's tiers all share one build today, so none of them reaches the farm; `docs/research/farm-dotnet-live-trial.md` names this open.

## Idea

Let a `shared_build` tier run on the farm: send the shared build's inputs with the tier and build once on the farm host, or send the built output.
Weigh it against the self-building tier the lym-csharp trial added, once `farm-dotnet-timing` gives figures.
