# Let a run session set the profile of a task it files on a sandbox hub

`trial-writer-task-profile` · Task · enhancement, board

Depends on: [`autonomy-two-levels`](design-autonomy-two-levels.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`intake-trusted-logins`](design-intake-trusted-logins.md), [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md)

## Seen

Found in `docs/research/area-trial-sandboxes-round-3.md`.
A trial run by a writer files tasks on a sandbox hub, but the board refuses the writer's session a task profile,
so every trial task ran on the default profile and the hub orch had to set each one.

## Operator decision (2026-12-17)

A run session may set the profile of a task it files on a hub that its own hub lists in `creel.sandbox_hubs`.

## What to build

The board admits `profile` in the writes a run session may make to a task on such a sandbox hub, on create and on a later upsert.
On its own hub, and on any hub not listed, a run session still sets no profile.
A profile whose block sets `beam.autonomy` stays refused to a run session everywhere.
