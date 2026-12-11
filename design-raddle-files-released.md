# Raddle files its tasks released, not as drafts

`raddle-files-released` · Task · enhancement, loom, shed · running · Code-Burler-Review

## Operator decision (2026-12-11)

Raddle files its tasks released, never as drafts.
Raddle's splits are tuned well enough that its tasks go straight into the parent's queue once its proposal is approved.

## What happens now

`internal/loomshed/raddlefile.go` files every task as a draft, "so a release stays the operator's",
and its closing line tells the reader that every filed task is draft until the operator releases it with `lym board set-status`.
`internal/loomshed/doc.go` says the same.
The autonomy module then forwards a draft offer for each filed task, and the orch or the operator releases each one by hand.

## The change

- Raddle files each task released, in the order of its proposal, with the `depends_on` the proposal gives it,
  so the parent's dobby starts each task once the tasks it depends on have landed.
- The proposal's approval stays as it is: nothing is filed before it.
- The closing line names the filed tasks as released.
- No draft offer is forwarded for a task raddle filed.
- The raddle stencil, `docs/` and the board skill drop every statement that raddle's tasks wait as drafts.
