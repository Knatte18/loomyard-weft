# A task that asks its writer to wire a sandbox hub is refused at the clone

`trial-writer-cannot-wire-hub` · Note · enhancement, fabric, loom

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

The task asked its writer to clone a sandbox hub, configure it and start one run there. `lym fabric clone` is refused from a task session outside .lym/harden-sandbox; hub-wide config writes and task creation are refused to it too. The writer stopped and the orch ran the three steps. Either a task body that asks for this should be caught when the task is filed, or a trial profile needs a way to build a real-remote sandbox hub.