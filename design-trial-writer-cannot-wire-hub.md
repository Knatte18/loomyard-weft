# A task that asks its writer to wire a sandbox hub is refused at the clone

`trial-writer-cannot-wire-hub` · Task · enhancement, fabric, loom · running · Code-Burler-Review

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

The task asked its writer to clone a sandbox hub, configure it and start one run there.
`lym fabric clone` is refused from a task session outside `.lym/harden-sandbox`; hub-wide config writes and task creation are refused to it too.
The writer stopped and the orch ran the three steps.

## Decision (operator, 2026-12-11)

Catch it when the task is filed:
a task write whose body asks the writer to clone a hub, write hub-wide config or create tasks on another hub
gets a warning naming those steps as the orch's or the operator's,
so the body moves them into the steps someone outside the run takes before it starts.
No trial profile gains the power to build a hub.
