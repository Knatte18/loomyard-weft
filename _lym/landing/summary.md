# Autonomy module carries triage, intake and tidy removals via lym verbs

At `full` autonomy the autonomy module now takes triage, intake and board-tidy removals.
It acts only through `lym` child processes and mails the orch the rest.
At `halts` the dobby's lines still go to the orch through the run relay, with two changes:
the dobby makes no sweep line there, and its own timed intake step is gone.

## What changes

- **Hand-over.**
  The dobby hands the module, in-process, each triage or sweep line, triage conclusion, tidy report and intake conclusion while the module runs (`autonomyengine.Module.Hand`, `internal/dobbyengine/module.go`).
  `Hand` returns one outcome (started, mailed, dropped because an agent lives, dropped because the start left out every note, or not sent).
  The dobby sets its triage memory from it.
  A dropped or unsent line leaves its notes fresh, so a later tick lines them again.
- **Triage.**
  A line whose `note-to-task` verdict is `module` runs `lym board triage start`.
  The dobby now splits a line by each note's verdict under its cell overrides, so notes that read `operator` go on a line of their own.
  A `Decision for <slug>:` note is left out of a triage line, as it already was of a sweep line.
  Sweep lines are made only while the module runs.
  Other refusals are mailed with the refusal quoted.
  A refusal over the worktree's own level is put to the operator.
- **Intake.**
  The module's timer replaces the dobby's timed intake step and runs `lym board intake start` once per `beam.intake_interval_min`.
  The verb takes `leave_out` and `named_waiting` and prints the left-out issues a fresh listing still shows open, each marked untrusted where it is.
  The memory of failed and already-named waiting issues moves from the dobby's state to the module's cache.
  When no agent starts, each waiting issue is mailed once.
- **Tidy.**
  The module reads the board-tidy report's `## Removals` list, re-reads each note with `lym board get`, and removes it with `lym board remove` only when it is still an unparked note, not a Sketch, with no outsider text or `recur`, and with the `revised` the agent read.
  It then mails the orch what it removed and what the re-check skipped, and keeps that per report so a retried hand-over takes no note twice.
  A report with no readable list, or a tidy that gave none, is mailed with no removal.
- **Release.**
  The module promotes and releases nothing itself.
  The triage agent it starts promotes notes and releases the tasks it makes.
  The module offers the orch every other releasable draft, read through `lym board release-offers`, and the orch releases or leaves it.
  A draft can be held by prose in its body, which Go cannot read, so a mechanical release could start work the operator is holding.
  The offers' cache now sits beside the intake and tidy memory.
- **Putting an item to the operator.**
  `stopclass.Decide` is asked per item, and `stopclass.OperatorReach` answers the channel for the item's level.
  At `full` that is a user note per entry plus one keyless `[operator] knock-off <slug>:` post to `<shortname>:SLACK` per instruction.
  At `halts` it is the orch's pane.
  New stencils word each channel, and `contracts/orchrole/orch-role.md` gains the Knock-offs rule and drops the keyed knock-off clause.
- **Board guard.**
  `agentname.ProgramAutonomy` names the module, and `checkModuleWrite` in `internal/boardengine/taskguard.go` refuses every write of that name except the removal of a note.
  The module's mail is signed `<shortname>:AUTONOMY`, and its verbs run under that unscoped name.
- **Orch routing.**
  While the module runs, triage, sweep and triage-conclusion lines are mailed to the worktree's own live orch through a new `Deps.LineOrch` seam.
  Release offers, intake and tidy mail keep the nearest live orch.
  A mail that fails because that orch is not live keeps the notes fresh.
- **Docs and glossary.**
  `docs/overview.md`, the autonomy pattern entry, the role files and the glossaries carry the two levels, the run relay and the module's board path.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy

## To check by hand

- Triage lines are mailed to the worktree's own orch rather than an ancestor's, through `LineOrch` in `mailOutcome` (`internal/autonomyengine/handover.go`) and its wiring in the dobby's module setup.
  Triage, sweep and triage-conclusion mail must go only to the worktree's own live orch, so confirm no other path reaches an ancestor orch.
- Nothing here ran against a real GitHub repository or a live Slack relay.
  `internal/beamcli/dobbyintake_realgithub_test.go` is removed with the dobby's intake listing, so the module's real intake listing has no such test.
- The removal re-check trusts the agent's reading that the named commit landed.
  The board's history is the only way back from a wrong removal.
