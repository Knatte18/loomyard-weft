# Start, conclude and hand on a cold triage agent at full autonomy

At `beam.autonomy` `full`, a `[dobby triage]` line no longer wakes the orch.
The dobby starts one cold triage agent on the line's notes instead.
The agent bundles notes into draft darn tasks, marks a note it leaves out with `triage_skip`, and hands anything it cannot settle to the orch.
At `off` and `halts` the line goes to the orch unchanged.

## What changes

- `internal/dobbyengine/triageagent.go` (new) starts the agent, and `triage.go` yields to it when the line's level reads `lym` on the new `triage-agent-start` row.
  A dobby runs at most one agent, counting one whose hand-on line is still owed.
  While one is in flight, a line at `full` does not go and its notes stay fresh; an owed line keeps `LineOwed`.
  A failed start or a missing seam posts the line as before, so no line is lost.
- The in-flight agent is kept in the dobby's state record, so a restarted dobby concludes it.
  The conclusion runs in a step of its own each tick, like `piecerStep`, so an adopt hold does not skip it.
- The dobby concludes on the tick the report reads, or at the deadline, stops the strand and removes the triage record.
  - `settled` records one `lym-settle` event with the triage agent as actor, naming each task made, note skipped and note waiting.
    It reaches the orch in the `[dobby report]` mail while `beam.orch_wake_batched` lists `lym-settle`, otherwise at once as a `[dobby triage-agent]` line.
    Delivery is judged at the level the line was posted at, kept in the in-flight state, through `deliversBatchedAt` in `reportflush.go`.
  - `escalate`, an unreadable report or the deadline owe the orch the line, re-rendered over the notes still covered.
    It ends with the tasks the agent made, the notes removed, and the agent's question or reason, and is posted each tick until it posts.
  - On a settle or a posted hand-on, the line's new notes enter the seen set and leave the held set, skipped notes included.
    A skip the orch clears later therefore lists on the next line that goes.
- `internal/boardengine/triageguard.go` gains `StartTriageRecord` and `RemoveTriageRecord`, which write and remove the triage record under its lock.
  The agent's board writes wait until the record stands.
- `internal/stopclass` gains three rows, `none` at `off` and `halts` and `lym` at `full`:
  `triage-agent-start`, `triage-agent-darn` and `triage-agent-skip`.
  `darn-from-triage` keeps `orch` at `full`.
- `internal/beamsetting` and the dobby's config template add the worktree-wide keys `beam.triage_agent` (`sonnet`) and
  `beam.triage_agent_timeout_min` (20, floor 1).
  Like the piecer's keys, they stay out of a run's settings and of the landing's config-change notice (`internal/landingshed/finalize.go`).
- `internal/agentconfig` and the `internal/shuttleparity` producer table gain the `triage` role.
  `internal/hubevents` counts `triage` strands among its deciding callers, so the agent's board writes and its settle reach `digest.md`;
  the `internal/reportcli` digest help says so.
- `internal/beamcli` wires the seams as `dobbyPiecerDeps` does.
  The launch carries no context cap, since the piecer's cap was set for Haiku workers.
- The stencil `contracts/stencils/beam/beam-template-triage-agent.md` (new, registered in `contracts/stencils/stencils.go`) is the agent's prompt.
- `contracts/orchrole/role-autonomy.md`, `contracts/orchrole/role-triage.md`, `docs/overview.md` and the glossary (`internal/heddleengine/glossary.md`) describe the agent.
  The orch's Releasing notes sweep now leaves a note whose `triage_skip` holds a reason.

## Design decisions

- Every task the agent makes stays draft, with no `depends_on`.
  The orch's Releasing notes pass sets `depends_on` and releases it.
  The board drafts a task made from a note even when the same write sets a null status, so the agent could not release one without a board change.
- The agent runs on Sonnet by default: grouping notes by package and judging what a darn run can build asks for more than a piecer's single stop.
- The orch's sweep may still take a listed note past `beam.triage_wait_h` while the agent runs.
  The board's write lock orders the two writes, and the agent reports a note it can no longer load as `gone`.
- The agent's prompt lists only the verbs whose row gives them to `lym` at the line's level.

## To check by hand

- The agent has not run against a live board.
  Run a `full` worktree with a few fresh `bug` notes and read the `lym-settle` event and the drafted tasks.
- The stencil says a refusal because a note is parked or carries `depends_on` is one to escalate, whatever way forward it names.
  The refusal-handling bullets for those two cases in `contracts/stencils/beam/beam-template-triage-agent.md` should be checked
  against the same rule in `contracts/orchrole/role-triage.md`.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
