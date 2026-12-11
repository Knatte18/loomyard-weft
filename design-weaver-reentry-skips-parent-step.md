# Weaver's re-entered attempt is not told the parent settled its needs-parent stop, so it reports NEEDS_PARENT again

`weaver-reentry-skips-parent-step` · Note · bug, weaver, stencil

Imported from [issue #437](https://github.com/Knatte18/loomyard/issues/437).

## What was seen

A Weave batch failed its drift gate on one intended cell, and the run stopped for the parent with `lym drift amend` as the way forward.
The parent ran `lym drift amend`, which recorded the amendment in `_lym/drift/scope.json`, and resumed the run.
Both attempts that started after the amend reported `NEEDS_PARENT` with no code change and did not let the batch gate run,
so the run blocked again on a stop already settled.
A read-only `lym drift check` on the batch head printed `would_pass: true`.

## Cause

- A `NEEDS_PARENT` report stops the attempt before the gate counts (`weaverengine/strand.go:244`),
  and the needs-parent stop re-enters the same batch on the same rung (`weaverengine/resume.go:378`).
- The re-entered attempt sees only the earlier failure through `{{.failure_digest}}` (`weaverengine/render.go:156`,
  the "Why this attempt exists" section of `contracts/stencils/weaver/weaver-template-batch.md`).
  Nothing tells it that the parent has since taken the step, so it repeats that only the parent's amend clears the gate.

## Workaround

A `lym loom decision add --by parent` stating that the amendment is recorded and that the batch reports OK and lets the gate run;
decisions reach every batch prompt through `citedDecisions` (`weaverengine/render.go:233`).
Then `lym loom resume`.

## Expected

The re-entry after a settled needs-parent stop tells the attempt which step the parent took,
such as the drift amendments recorded since the stop, and the attempt lets the gate run before it reports `NEEDS_PARENT` again.
