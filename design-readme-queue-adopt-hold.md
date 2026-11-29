# Board README drops the queue number of a task an adopt hold holds

`readme-queue-adopt-hold` · Note · enhancement, board

Depends on: [`board-readme-views`](design-board-readme-views.md)

## Seen (2026-11-29, board-readme-views Code-Review round 1, F7)

The README shows a queue number only on a startable task, but counts only dependencies.
A released task an adopt hold holds keeps its number, though the dobby treats it as held (`heldByEntry`, `internal/dobbyengine/starts.go`).
The parent took the dependency-only reading for that run.

## Idea

Treat a released task with an adopt hold as held in `startPlacesOf`, reading the hold through boardengine's `Owners.HoldOf` over the owners the render already loads in `readmeOwners`,
so its queue cell shows `held by <machine>`.
A pause entry and another machine's ownership stay outside the render.
