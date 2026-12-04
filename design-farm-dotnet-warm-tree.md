# Farm keeps a warm .NET working tree per hub

`farm-dotnet-warm-tree` · Task · enhancement, farm, dotnet

Depends on: [`farm-dotnet-timing`](design-farm-dotnet-timing.md), [`farm-dotnet-system-libs`](design-farm-dotnet-system-libs.md)

## Idea

The farm keeps one working tree per hub, with its `obj/` and `bin/` directories, so a .NET tier run builds incrementally instead of from scratch.

## Why it is apart

`farm-language-seam` split it off: it is a performance step independent of correctness,
and it touches the run-directory lifecycle and the tree store, the riskiest farm code.
The seam has landed (`17b00ba3a`).
Measure a cold .NET tier run on the farm first, and build this only if the build time dominates.

## Trial result (2026-12-03, farm-dotnet-live-trial)

The live trial (`docs/research/farm-dotnet-live-trial.md`) has landed, but no farm run ran a test, so no farm build time was measured.
It found two faults: `dotnet` does not start on the farm (`farm-dotnet-exec-denied`), and a `shared_build` tier never reaches the farm.
`farm-host-silent-local` has since landed (`3a2f0a419`): a call that asks for the farm now prints why such a tier stays local,
but a shared build still does not run on the farm.
The trial's second warm run sent no packages and almost no tree, so the farm already kept both between runs;
re-measure the build time once a .NET tier runs on the farm before building this.
