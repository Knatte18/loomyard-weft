# An operator step an agent asks for reaches the operator

`answerer-swallows-operator-step` · Task · bug, orch, tender · draft

Depends on: [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md), [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md)

## Seen

On 2026-12-18 at 08:13 the writer of tenting-dotnet-nuget-denied changed its trial policy copy
and asked its parent to have the operator run `lym tenter approve` on it.
The answerer took the question and told the writer to wait for the approval, which it did.
Nothing reached the operator or the orch: no knock-off, no user note, no chase.
The run sat at Darn-Write "held running" for 30 minutes until the operator saw it.

## Idea

A question whose answer is a step only the operator can take, such as `lym tenter approve`,
is the `orch-choice` row's exclusion ("a step that needs the operator's terminal or hands").
The answerer must hand such a question on to the orch, never answer it,
and lym must then file it on the board as a `user` note naming the exact command,
the way board-policy's Notes section asks for a tenter approval (operator, 2026-12-18),
and close that note once the step shows done, such as an approval that now passes.
Beside that, a run held at a writer's row with no agent turn for a stated time
should reach the chase and the knock-off, as other stalls do.
