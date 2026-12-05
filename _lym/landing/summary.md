# Start, conclude and hand on a cold triage agent at full autonomy

At `full` autonomy a dobby now gives each `[dobby triage]` line to a cold triage agent instead of waking the orch.
The agent bundles the line's notes into draft darn tasks or marks a note `triage_skip`.
Whatever it cannot settle goes back to the orch.
The piecer, which already takes run notices, set the pattern this follows.

## What changes

- **Start.** Where `postTriage` would post a line at a level whose new `triage-agent-start` row reads `lym`, the dobby starts one triage agent on that line's notes instead.
  The line's listed notes and their new and due marks become the agent's listing.
  The line is recorded as a `triage` event, as a posted line is.
  A dobby runs one agent at a time, counting one whose hand-on is still owed.
  While one runs, a line at `full` does not go: its notes stay fresh and `LineOwed` stays set.
  A failed start, or a missing seam, posts the line as before.
  Lines at `off` and `halts` are unchanged.
- **Record.** The dobby writes the triage record (`boardengine.TriageRecord`: strand and listing) at `.lym/beam/triage.json`.
  It holds the record's lock from before the launch, so the strand's first board write waits until its record stands.
  The board's existing guard then holds the strand to its two writes.
  The record is removed at the conclusion.
- **Conclusion.** `concludeTriageAgent` runs at the head of `runTriage` on every tick, before the adopt-hold check, so an adopt hold does not skip it.
  It concludes the agent once its YAML report reads, or at its deadline, which waits at a usage limit move out.
  - `settled`: the line's new notes enter the seen set and leave the held set, and its due notes the due-listed set.
    One `lym-settle` event, with the agent's strand as actor, names each task made with its notes and each note skipped, waiting or gone.
    Its delivery is judged at the line's level, which the in-flight state keeps.
    It is batched while `beam.orch_wake_batched` lists `lym-settle`, and otherwise posted as a `[dobby triage-agent]` line.
  - `escalate`, an unreadable report or the deadline: the line is owed to the orch, rendered again over the listed notes still covered.
    It ends with the tasks made and notes removed, read from the board, and the agent's question or reason.
    It is posted on every tick until it posts, and only then do its notes enter the seen set.
    So a skip the orch clears later finds the note seen and not held, and the next line lists it.
- **State.** `State.TriageAgent` keeps the agent in flight or owing its hand-on, so a restarted dobby concludes it.
- **Settlement table.** Three new action rows: `triage-agent-start`, `triage-agent-darn` and `triage-agent-skip`.
  Each reads `none` at `off` and `halts` and `lym` at `full`, and answers at `off` when the level does not read.
  The agent's prompt lists only the writes whose row gives them to `lym`.
- **Config.** `beam.triage_agent` (`sonnet`) and `beam.triage_agent_timeout_min` (20, at least 1) are worktree-wide keys.
  They are declared in `beamsetting` and defaulted in the dobby's template.
  Run settings never carry them, and the landing's config-change notice leaves them out.
- **Role and stencil.** The `triage` role joins `agentconfig` and the stencil registry's opening stencils.
  `TriageAgentSpec` joins the shuttle parity producers.
  The new stencil `contracts/stencils/beam/beam-template-triage-agent.md` states the steps, the never-list, the escalation cases and the report keys.
  It also says every task the agent makes stays draft.
  The launch has no context cap.
- **Events.** `hubevents` counts the `triage` role among its deciding callers, so the agent's board writes and settles land in `digest.md`.
- **Docs.** The orch's `role-autonomy.md` seats triage on the triage agent and says how its settle and hand-on reach the orch.
  Its Releasing notes sweep now leaves a note whose `triage_skip` holds a reason.
  `role-triage.md` says a line at `full` arrives only as a hand-on, and how the orch overrides the agent.
  `docs/overview.md`, the glossary and the package docs describe the agent.

## Design decisions

- The agent never sets `depends_on` and releases nothing.
  The orch's Releasing notes pass sets `depends_on` on every draft task and releases it.
- The triage record's writer sits beside its reader in `internal/boardengine/triageguard.go`.
  `StartTriageRecord` holds the lock through the launch, and `RemoveTriageRecord` clears it.
  The record's lock path then has one owner.
- The record needs the strand's full agent name, which `AgentShuttle.Start` does not return.
  `TriageAgentShuttle` adds `StartNamed`.
  The hub's `runnerAgentShuttle.Start` now delegates to it, which shrinks `internal/beamcli/dobbydeps.go`, so its file-length ratchet entry is lowered.
- `deliversBatched` is split so that `deliversBatchedAt` takes a level read.
  The settle, which has no run slug, is then judged at the line's own level rather than through `Report.Level(slug)`.
  The line's level comes from `postTriage`'s per-level loop, not from `Triage.Level`.
- The triage agent's seams sit in `TriageDeps.Agent`, and its conclusion is called from `runTriage`.
  This keeps `internal/dobbyengine/loop.go` under the 1000-line cap.
- The hand-on reads the tasks made and notes removed through the existing `Deps.Tasks` board reading.
  A listed slug that is now a task counts as made, and one the board no longer holds counts as removed.

## Tests

- `internal/dobbyengine/triageagent_test.go` is one broad test over the triage step and the conclusion, with stand-in seams.
  It covers the start in place of the post, a held second line with `LineOwed` kept, a settle posted or batched, and the escalate, unreadable-report and deadline hand-ons.
  It also covers a skip cleared after the conclusion or while the agent runs, a hand-on retried until it posts, a failed start, a line at `halts`, and a restarted dobby.
- `stopclass`, `hubevents` and the dobby's config test each gain their rows, and the shuttle parity producers list `TriageAgentSpec`.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
