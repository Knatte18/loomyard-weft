# Push a paused run and alarm the orch when a hub owes origin too long

`paused-run-commits-unpushed` · Task · bug, fabric, tender, dobby · running · Code-Burler-Review

## What was seen (operator, 2026-12-07)

Run `autonomy-executors` was paused at 2026-12-06 20:13 by EXTERNAL and never resumed.
Its darn writer still made three code commits on 2026-12-07 between 08:00 and 08:04.
The pusher stops on a pause, so none of them reached origin.
The hub's status bar showed `sync: 142m`, and nothing else said so: no notice reached the orch.
`lym loom pusher --push-now`, run by hand, exited at once and wrote no log line.

Operator decision (2026-12-07): a hub must sync continuously, since work that sits off origin can be lost;
and a hub that has owed origin for long must raise an alarm that reaches the orch, so the orch finds out why.

## Work

- Keep pushing a paused run's commits, since a pause stops agents and not the safety copy;
  or, if a pause must stop pushes, refuse commits in a paused worktree.
- The dobby posts a notice to the orch when the hub's sync field passes a threshold,
  naming each target that owes origin, since when, and why its pusher does not push it.
- A pusher that declines to push says why in its output and its log.
