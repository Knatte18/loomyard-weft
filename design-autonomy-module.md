# Full autonomy as a dobby-driven module that acts, spawns cold agents or mails the orch

`autonomy-module` · Task · sketch, dobby, orch, arbiter, creel · starting · Worktree-Create

Decision record: [Sketch](decision-autonomy-module.md)

## Seen (operator and orch, 2026-12-06)

- Full autonomy lives mostly in the orch's prompt: `role-autonomy.md` holds instructions that apply only at `full`.
  An orch started below full never gets them, and an orch raised to full while it runs does not get them injected,
  so the orch's behaviour at full depends on when it started.
- In one afternoon at full the orch still took calls that are mechanical or need no orch:
  removing a ruling note after its run landed, removing a duplicate ruling note, promoting and releasing an upkeep bug note,
  settling a budget or hard-cap escalation the arbiter may not settle at full (by flipping the worktree's autonomy to `halts` and back),
  granting a research run's measurement calls, answering a writer's question about how to run its trial,
  and recording `No test seam` for a dead-code removal.
  The tidy agent asks the orch to remove notes, since it may not remove one itself.

## Idea (operator, 2026-12-06)

- Full autonomy is a Go module of its own, driven by the dobby, that reads what it needs itself.
  For each thing to be done it either:
  1. does it itself when the step is mechanical,
  2. spawns a dedicated cold agent for it, or
  3. has the orch do it, by creel mail.
- The orch then behaves the same at every autonomy level.
  `role-autonomy.md` goes away.
  In its place the orch's prompt always carries one short rule:
  mail from the autonomy module's sender (such as `ly:AUTONOMY`) comes from the autonomy module, and the orch does as it says.
