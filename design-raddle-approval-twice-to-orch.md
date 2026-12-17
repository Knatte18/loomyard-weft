# A raddle approval question reaches the orch twice, once through the answerer

`raddle-approval-twice-to-orch` · Task · bug, dobby, loom · draft

Depends on: [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md), [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md)

## Seen

On 2026-12-17 the raddle agent of autonomy-full-module asked for approval of its proposal.
The orch got it twice: once as a run post (#8861) saying the proposal waits for approval,
and once more (#8866) after the answerer took the question and handed it on, since a raddle approval is the orch's alone.

## Idea

Route a question the answerer may never settle, such as a raddle approval, straight to the orch,
and send the orch one item per question rather than a run post beside it.
