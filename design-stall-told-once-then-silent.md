# A standing stall is told once and then never again

`stall-told-once-then-silent` · Note · bug, dobby

Depends on: [`stall-watch-holes`](design-stall-watch-holes.md)

## Seen

Runs stood on after the watch had spoken once:
`ts-loomcli-queue-flows` 57 minutes after its chase,
`gate-target-list-read-cost` 50 and `peer-link-core` 21 minutes after their posts,
and `tenting-na-without-landlock` 787 minutes after its knock-off.

## Cause

In `internal/dobbyengine`, a stall gets one chase and at most one post, and an idle or row-overrun stall no post (`chaseStall`).
A chased stall covers every later one at the same row visit (`coverStall`), and the nudge is one per visit.
An open post is repeated only while the operator's presence says Slack (`remindOfWaits`).

## Idea

- A stall that still stands a set time after its chase or post is told again.
- The orch can answer a chase with "wait until", so a wanted wait stays quiet and then comes back.

Report: `docs/research/stall-watch-holes.md`, cause 4.
