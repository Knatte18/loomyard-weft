# Full autonomy: lym releases notes, tidies done notes, holds held rounds

At `full`, three kinds of work the orch used to do by hand now run without it:
note bundling and release, the removal of notes a landing finished, and the hold of a review round the settlement table holds.

## Settlement table

- `darn-from-triage`, `darn-from-note`, `motif-from-note` and `release-draft` read `lym` at `full`, and the first three now say they hand the notes to the triage agent.
  `triage-agent-darn` widens to darn or motif drafts.
- Two new rows read `operator`/`none` below `full` and `lym` at `full`:
  `tidy-remove-note` and `held-round-hold`.
- The triage step's coverage rule and its line wording ask `darn-from-triage` for `lym` where they asked for `orch`.
  A triage line at `full` now asks only for draft tasks, since lym releases every draft.
- The autonomy module gives an item whose row reads `lym` the orch frame.
  Such an item reaches the orch only as a hand-on from the cold agent that took it.

## Board tidy (D7, D9)

Where `tidy-remove-note` answers `lym` at the dobby's own level, the board-tidy prompt has the agent remove a note whose whole work a landed commit already did, with a why naming the commit.
The template has an optional `remove_notes` marker for this.
The agent never removes a task, a project, a Sketch, a parked entry or one carrying `outsider_text`, and a partly done note stays a report line.
The upkeep fragment files a dead-code note labelled `enhancement`, so its run meets no red-first gate.

## Triage agent and the sweep line (D8, bundling)

- The triage agent may make a draft motif task for a note that needs a Discussion where `motif-from-note` reads `lym`.
  The board's triage guard now admits recipe `motif` besides `darn`.
- After each triage step, while no triage agent is in flight, the dobby starts one on a sweep line.
  The line covers the notes triage did not take: notes triage does not cover, and covered notes still notes past `beam.triage_wait_h`.
  It takes only notes at a level where `darn-from-note` reads `lym`.
  It skips a Sketch, a note carrying `outsider_text`, a parked note, a note with a `triage_skip`, and a note titled `Decision for <slug>:`.
  The dobby's state record keeps the swept notes, so no later sweep lists them again.
  A sweep the agent escalates is handed on to the orch as the sweep line.

## Release (D8 release, D5 clause)

Each tick the autonomy module releases every unparked draft task under its worktree for which `release-draft` reads `lym` at the task's level.
- Before the release, the task's `depends_on` gains every running or released task that shares a module label with it, and each task released ahead of it in the same tick.
  Module labels are the board config's non-type labels.
  A task that already waits on it, directly or transitively, is left out, so the board's cycle check never refuses the write.
- A task in a project other than a done project or a beam is released only through its project, once every draft member qualifies.
  `SetStatusReleasingProject` releases the project with all of its draft members.
- The module reads each draft again before writing.
  It drops a release the board refuses, recording that once.
  Each release is recorded as a hub event and sent to the orch as one `released <slug>:` line, for information only.

## Held rounds (D10)

Where `held-round-hold` reads `lym`, the module holds a run on two kinds of item.
In both cases it uses `tendercli.HoldRun`, the same pause path as `lym tender pause --hold`:
- **An arbiter hand-on with no open option.** This is a review or budget escalation whose round `arbiterstop.RoundHeld` reads as held:
  either an input that could not be read, or a budget round whose one continue is spent while a BLOCKING finding is open or the gate is red.
  The hold note names the findings or the unread input and the way forward.
  The module also posts one `[operator] held <slug>:` line to Slack.
- **A halt stamped `settle: operator`.** The module holds the run and posts nothing more, since that halt's knock-off already stands.

Each halt is held once: the relay record keeps its key, recorded before the hold.
A hold another machine's ownership refuses leaves the knock-off or held line standing alone.
The orch gets such an item for information, and a question from a held run is settled unanswered.
The module never writes `beam.autonomy`, and the `budget-accept` and `accept-held` rows are unchanged.

`role-autonomy.md`'s Releasing notes section and its held-round lines are reworded so the orch no longer repeats this work.
`role-triage.md`, `role-cold-agents.md` and the overview follow.

## Design decisions

- The sweep runs in the dobby's triage step, not in the autonomy module.
  The triage agent's start, its one-agent-per-dobby bound and its conclusion all live there, and the module cannot start an agent.
  The module owns the release and the hold.
- The board config holds no structured name for the bundled-fixes project, so the release does not single it out.
  A task in that project goes through the project rule like any other project's.
- The old pass also kept a note when a dependency chain led to a parked entry or to work outside lym.
  The release does not carry that rule over, because D8 does not list it.
  A release the board refuses is dropped and retried on later ticks.
- The module learns of a held round from the halt stamp a hand-back notice carries: class, settle verdict and halt key.
  It then reads the run's escalation facts through `arbiterstop.RoundHeld`.
  That function asks the settlement table and compares no level.
- `ruling-note-prune` (D6) is not built: no row, no prune list and no ruling-note removal.

## Tests

- `TestModule_ReleasesTheDraftTasksAtFull` (autonomy module) runs over a real board and creel store:
  - A draft that shares a module label with a running task is released with `depends_on` naming it.
  - A task that shares only a type label adds no edge.
  - A parked draft stays draft.
  - A project's draft members stay draft until every member qualifies, and are then released together.
- `TestModule_HoldsARoundTheTableHoldsAtFull` (autonomy module):
  - An arbiter hand-on over a spent budget holds the run once, with a note naming the open finding, and posts one held line.
  - A `settle: operator` halt holds with no further line.
  - Both reach the orch for information.
  - At `halts`, nothing is held.
- `TestRoundHeld` pins which escalated rounds are held and what the note names.
- A new triage-agent case pins the sweep line: its listing, the skipped notes, the motif write and the swept record.
- The triage guard pins that a motif draft passes and another recipe is refused.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
