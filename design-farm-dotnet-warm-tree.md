# Farm keeps a warm .NET working tree per hub

`farm-dotnet-warm-tree` · Note · enhancement, farm, dotnet

Depends on: [`farm-dotnet-exec-denied`](design-farm-dotnet-exec-denied.md), [`farm-host-silent-local`](design-farm-host-silent-local.md)

## Idea

The farm keeps one working tree per hub, with its `obj/` and `bin/` directories, so a .NET tier run builds incrementally instead of from scratch.

## Why it is apart

`farm-language-seam` split it off: it is a performance step independent of correctness,
and it touches the run-directory lifecycle and the tree store, the riskiest farm code.
The seam has landed (`17b00ba3a`).
Measure a cold .NET tier run on the farm first, and build this only if the build time dominates.
