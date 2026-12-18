# The autonomy module carries triage, intake and tidy removals

At `full`, the autonomy module (`internal/autonomyengine`) now does the board work its settlement rows give it:
it starts the triage agent, runs the timed intake and removes the notes a board tidy reports as done.
It still acts only through `lym` verbs run as children and its own creel mail to the orch.
At `halts` nothing of this runs, and the lines go to the orch through the run relay as before.

## What changes

**Hand-over from the dobby.**
While the module runs, the dobby hands it each line it would post the orch for a step a module row covers,
within its own tick: triage and sweep lines, a triage agent's settle line and hand-on, an intake conclusion and a board-tidy report.
`Module.Hand` returns an outcome (started, mailed, dropped over a live agent, dropped because every note was left out, or not sent),
and the dobby sets its triage memory by it.
The module asks `stopclass.Decide` per item at the item's own level:
on `module` it runs `lym board triage start`, on `operator` it mails the orch the line with the instruction to put it to the operator.
The dobby already split triage lines by level and by each note's `note-to-task` verdict, so each line carries one verdict.
A note titled `Decision for <slug>:` is now left out of a triage line, as it already was out of a sweep line,
and no sweep line goes while the module does not run.

**The operator's channel.**
`stopclass.OperatorReach` (new) answers how an instruction puts an item to the operator.
At `full` that is a user note per entry plus one keyless knock-off line to Slack, both naming the exact commands.
At `halts` it is the orch's pane.
The operator instruction of a forward file now names that channel from its own stencil (`autonomy-reach-*`).
The run relay's and the module's instructions both fill it in.

**Intake timer.**
The dobby's own timed intake listing is gone.
On each probe tick the dobby runs the module's timers.
On a tick of the prime's dobby that schedules, it passes `beam.intake_interval_min`,
and where the `intake` row reads `module` the module runs `lym board intake start` once per interval.
The verb takes an optional payload `{"leave_out":[...],"named_waiting":[...]}`:
issues an agent reported failed stay out while open, and issues already named as waiting stay out while they read untrusted.
It now prints `left_out`, each left-out issue still open with its trust.
The module keeps both lists in its never-tracked cache and drops an issue once `left_out` shows it closed or trusted.
A listing that started no agent owes triage its line, and the module mails the orch each new waiting issue once.
The dobby still concludes the intake agent at every level, and hands the conclusion to the module while it runs.

**Tidy removals.**
The board-tidy agent no longer removes notes at any level.
Its report lists them under `## Removals`, one item per note: `` - `<slug>` revised `<revised>` commit `<commit>` ``.
At `full` the module reads that list and asks `tidy-remove-note` at each note's own level and cell overrides.
It reads the note again with `lym board get` and removes it with `lym board remove`, its why naming the commit.
It removes the note only while it is unparked, no Sketch, with no outsider text and no `recur`, and with the `revised` time the agent read.
Each removal and skip is written to the cache as it is made, so a report handed again after a failed mail is mailed from that memory.
The orch then gets the report with what was removed and what was skipped, and takes the rest of the report.

**Board admission.**
The board admits from `<shortname>:AUTONOMY` (unscoped or beam-scoped) only the removal of a note.
The removed slug dropping out of other entries' `depends_on` and `ahead_of` counts as part of that removal.
The program name moves to `agentname.ProgramAutonomy`.

The glossary, the overview's autonomy prose, `PATTERN-autonomy-module`'s background and the orch role's tidy rule say the same.

## Behaviour to know about

- The dobby's state record drops its `intake` memory, which the module's cache now holds.
  After the upgrade, the first timed listing takes in again an issue an earlier agent reported failed,
  and names a waiting issue to the orch once more.
- The release offers and the intake timer run on probe ticks only, no longer on every dobby tick.
- The module mails the nearest live orch up the beam chain, where a triage line through the relay went to the worktree's own orch alone.
- A triage line whose start leaves out every note now keeps its notes fresh, logged once per episode,
  where it used to mark them listed; a later line takes only those the dobby's filters still cover.
- A beam.yaml that does not read skips the module's intake timer for that tick, not its other timers.
- `internal/beamcli/dobbyintake_realgithub_test.go` goes with the dobby's own listing it tested.
  The GitHub issue read keeps its own real GitHub test in `internal/hubissues`.

## Design decisions

- `lym board intake start` takes two lists, not one.
  A failed issue stays out while it is open,
  and a named waiting issue only while it reads untrusted, so one vetted since is taken in.
  One list cannot tell the two apart.
- The tidy line mailed to the orch uses the orch instruction with the operator's channel added,
  since the orch takes the report's other steps itself and only a skipped removal over the `tidy-remove-note` row goes to the operator.
- The module reads Sketch-ness through a `Deps.IsSketch` seam wired to the board's own check,
  since its import set admits no board package.

## To check by hand

- The module's flow test (`internal/autonomyengine/handover_test.go`) answers `lym board triage start` and `lym board intake start`
  with outputs it writes in the shape those verbs print.
  The dobby's tests stand in for the module behind `Deps.Module` the same way.
  No test drives the module's child processes against the real verbs, so read the two envelopes against `internal/boardcli`.
- The intake verb's test does not cover a `named_waiting` issue that has since turned trusted, since taking it in starts a real agent.
- Nothing ran the module at `full` on a live hub.
  The board-tidy agent writing its `## Removals` section in the form the module reads is held only by its prompt.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
