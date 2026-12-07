## Goal

Autonomy module executors: tidy removals, note bundling and release, held rounds

Takes: autonomy-core's module, dispatch and D4 mail. Builds nothing of D6, which the operator dropped (2026-12-06). Builds D7 whole (the tidy-remove-note row and the tidy stencil's removal at full), D8 whole (the four row flips and texts, the triage-agent-darn text, triage.go's darn-from-triage checks flipped to lym, the module's bundling sweep line to the triage agent with its skip list, the triage stencil's motif drafts, and the module's release with its mechanical depends_on and project rule), D9 whole (the upkeep fragment files a dead-code note as enhancement) and D10 whole (the held-round-hold row, the hold through lym tender pause --hold, the [operator] held line to SLACK). From D5 it builds one clause: the release reads a draft's status again before it writes and drops a release the board refuses. It rewords role-autonomy.md's Releasing notes pass and escalation lines so the orch does not repeat what the module now does; the file itself goes in autonomy-orch-prompt.
Delivers: At full, the tidy agent removes done notes itself, notes become released draft tasks without the orch, and a held round is held by lym, never flipped.
Exports: stopclass rows tidy-remove-note and held-round-hold (asked by the module and by dobbyengine's tidy start, in this part); the triage agent's sweep line (sent by the module, in this part)

## Scope

The part changes these packages:

- internal/autonomyengine (about 900 changed lines)
- internal/dobbyengine (about 300 changed lines)
- internal/beamcli (about 120 changed lines)
- internal/stopclass (about 80 changed lines)
- docs (about 15 changed lines)
- contracts/stencils/beam (about 120 changed lines)
- contracts/orchrole (about 40 changed lines)

## Decisions

### D6 — Dropped: no ruling-note prune (operator, 2026-12-06)

Arbiter rulings no longer reach the board: the task `arbiter-rulings-off-board`, which lands before this part, keeps them on the run.
So this part builds nothing of D6: no `ruling-note-prune` row, no prune list in the dobby state record, no change to `clearDoneRuns`, and no duplicate removal.
The text below is the dropped design, kept only so the decision ids stay stable; build none of it.

A new row, `ruling-note-prune`, reads `none` at `off` and `halts` and `lym` at `full`.
Each tick at `full`, the module removes, with a why, a board note under its worktree titled `Decision for <slug>:` once task `<slug>` has landed.
Landed reads from the dobby's landing count, never from the board's `done` status, which also covers an entry closed by hand.
The run's own status is no source: `clearDoneRuns` (`internal/dobbyengine/donerun.go`) removes the run directory within ticks of the landing.
Each landing the dobby counts as this machine's is also listed in its state record as one to prune (new), as `LandedSinceDescribe` lists one to describe.
`clearDoneRuns` clears such a run only once its landing is counted, so the listed slug outlives the run's status.
At `full` the module prunes each listed task's notes and drops the slug once the prune succeeds, so a failed board read or write is tried again next tick.
Below `full` it drops a listed slug unpruned.
These landings are never listed, and their notes stay:
one the dobby's first read baselined, one whose run was cleared before the change,
and one whose Land entry names no machine or another machine, which the dobby never counts (`battencli.DobbyLandings`).
It also removes a duplicate: of two or more notes whose body opens `The arbiter of run` and whose titles and bodies are both equal, it keeps the oldest.

Bound: only notes of kind `note` titled `Decision for <slug>:` are removed.
A note whose task has not landed stays, even when the task has left the board, since a re-filed task under the same slug still reads it.
A note that is a Sketch, is parked or carries `outsider_text` stays.
A parent's decision note, one whose body does not open `The arbiter of run`, is never removed as a duplicate.

Rationale: both removals are mechanical, and the orch spent turns on them.

### D7 — The tidy agent removes notes itself at `full`

A new row, `tidy-remove-note`, reads `operator` at `off` and `halts` and `lym` at `full`.
At `full` the tidy agent's stencil lets it remove a note whose work a landed task's commit already did, with a why naming the commit.
At `off` and `halts` it lists the note in its report, as it does today.

Bound: never a task, a project, a Sketch, a parked entry or one carrying `outsider_text`.
Removing a note whose work is only partly done stays a report line.

Rationale: the tidy agent asked the orch to remove notes only because its stencil forbade it.
The removal needs only the landed commit and the note, which the agent already reads.

### D8 — Notes become tasks without the orch at `full`

At `full`, the rows `darn-from-triage`, `darn-from-note`, `motif-from-note` and `release-draft` change from `orch` to `lym`.
The `triage-agent-darn` row's text widens to darn or motif draft tasks.
No row reads "make and release" for an actor that only releases, so three rows' text changes:

- `darn-from-triage`: "hand triaged notes to the triage agent, to bundle into a darn task";
- `darn-from-note`: "hand a note triage did not take to the triage agent, to bundle into a darn task";
- `motif-from-note`: "hand a note that needs a Discussion to the triage agent, to bundle into a motif task".

The orch's Releasing notes pass is replaced by two steps.
The sweep asks `darn-from-note`, or `motif-from-note` for a note that needs a Discussion.
The triage agent's making asks `triage-agent-darn`.
The release asks `release-draft` for every draft, whichever notes it came from.

1. **Bundling.**
   Each tick, the module gathers the notes the pass covered, if no triage agent is in flight for the worktree:
   notes past `beam.triage_wait_h` that triage did not take, and notes of types outside triage.
   It hands them to the triage agent on a sweep line.
   The agent groups and bundles them as it does triaged notes, and makes draft tasks of recipe `darn`, or `motif` for a note that needs a Discussion.
   These notes are skipped, as the Releasing notes pass skipped them:
   - a Sketch;
   - a note carrying `outsider_text`, `parked` or `triage_skip`;
   - a note whose work needs a project or profile `wide`;
   - any note titled `Decision for <slug>:`.

   A note the tidy agent removed between the read and the merge is dropped from its group.
2. **Release.**
   The module releases each draft task under its worktree that is not parked, whether triage or the sweep made it.
   It writes `depends_on` mechanically:
   each running or released task that shares a module label with it, and each task this pass releases ahead of it that shares one.
   Module labels are the board config's label vocabulary, and type labels are its type list, which `internal/loomcli/raddlecontext.go` already reads.
   It drops a candidate that waits on the task directly or through other tasks, since the board's cycle check refuses a transitive cycle (`internal/boardengine/layer.go`).
   It applies the pass's project rule: a task in any other project is released only through its project, once every draft member qualifies.

Every write carries a why naming the notes, the draft task or the project.
The module posts one status line per release to the orch through D4 for information, opening `released <slug>:`, and never to Slack.

Bound: the module never promotes a note itself.
Only the triage agent makes draft tasks, under its existing rows.
The module never sets profile `wide`, makes a project or lifts a park.
A tidy agent's upkeep `bug` note flows through the same steps, since triage covers `bug` at `full`.

Rationale: bundling needs judgment, and the triage agent already holds those rules.
Release and its `depends_on` rule are mechanical.

### D9 — A dead-code note the tidy agent files is no bug

The tidy agent's upkeep fragment files a dead-code removal note labelled `enhancement`, not `bug`.
Its run then meets no red-first gate, and no `No bug fixed` record is needed.
Upkeep gate failures stay `bug` notes.
A `bug` entry filed another way still halts at the red-first gate, and its halt reaches the orch through D4.

Rationale: removing dead code fixes no fault.
The `bug` label made every such run halt for a parent call that is always the same.

### D10 — lym holds a round the table holds at `full`

A new row, `held-round-hold`, reads `none` at `off` and `halts` and `lym` at `full`.
Two items at `full` trigger it:

- an arbiter hand-on with no open option, such as a budget escalation whose accept the table gives nobody at `full`, or a round over an unreadable input;
- a halt notice reading `settle: operator`, as a hard-cap round `AwaitsOperator` keeps makes, which lym already posts to Slack as a knock-off.

For a hand-on, the module holds the run with `lym tender pause --hold`, with a note naming the open BLOCKING findings or the unread input and the way forward.
It then posts one `[operator] held <slug>:` line to `<shortname>:SLACK`.
For a `settle: operator` halt it holds the run the same way and posts nothing more, since the knock-off already stands.
When the hold is refused because another machine owns the run, the knock-off or held line stands alone.
The `budget-accept` and `accept-held` rows do not change.

Bound: it holds only on those two items.
It never accepts or continues a round.
It never changes `beam.autonomy`, which the `set-autonomy` row keeps the operator's.
A hold the module places draws no notice to the orch: `lym tender pause --hold` posts none.
The runner's notice through `orchcli.NotifyAsker` (`internal/loomcli/wiring.go`) is for a held turn end,
and it sends nothing while a pause covers the run (`internal/shuttleengine/hold.go`).

Rationale: the table holds such a round at `full` by design.
The orch's flip to `halts` and back defeated that hold and took an operator-only step.

## Constraints

- `PATTERN-autonomy-table`: every new row lives in `internal/stopclass`, and every site asks `stopclass.Decide`, the reroute in `internal/orchroute` included.
  Neither the module nor `orchroute` compares a level, and `TestAutonomyLevels_ComparedOnlyInStopclass` must still pass.
  This entry changes as listed below, because the orch's role text no longer renders the table.
- `PATTERN-agent-addressing`: the module's names are built through `internal/agentname`, and every message goes through creel.
- `PATTERN-stencil-ownership`: the module's and the answerer's stencils are read at call time through `stencilstore`.
- `PATTERN-shuttle-provider-seam` and `PATTERN-reed-panes`: the answerer starts through `shuttleengine` in a pane, never headless, as the piecer does.
- `PATTERN-lym-files` and `PATTERN-tolerant-records`: the forward files and the relay record live under `.lym`, named through `lymdirs`, and the record is written through `internal/state`.
- `PATTERN-hub-events`: every module action records its event through `internal/hubevents`.
- `PATTERN-config-layers` and `PATTERN-config-key-names`: `beam.answerer` and `beam.answerer_timeout_min` are per-worktree keys.
  They are read through `dobbyengine`'s lookup and named by `configengine`'s key-name helper.
- Fact, from `internal/creelengine`'s package doc and `internal/creelengine/fold.go`: a program becomes a receiver once it has read, and the readers are journaled, so a program stays a receiver after its process ends.
  `creelcli.NewProgramClient` and its scoped form give a Go client that reads, posts and posts tagged as a program.
- Fact, from `internal/creelengine/verbs.go`: a message must fit one hook delivery, and a longer one is refused with the way forward of mailing a file's path.
- Fact, from `internal/creelengine/chase.go` and `internal/creelengine/verbs.go`: the chase and the open-question count run only on a message a strand holds.
  `isChaseable` and `isOpenQuestion` both need a strand holder, and `AwaitsReply` counts a question its strand asked only when `isOpenQuestion` does.
- Fact, from `internal/orchcli/notify.go`: halt and row notices resolve their orch through `orchroute.FromPair`, `orchroute.From` and `orchroute.Destination`.
  Only `lym creel post --parent` and the hold notice use `orchroute.Asker`.
- Fact, from `internal/stopclass/actions.go` and commit `8564908b9`: `budget-accept` reads `none` at `full` by design.
  At `full` the `accept-held` row is `held`, so no accept passes a round over an open BLOCKING finding.

## Auto-mode assumptions

- The entry says `role-autonomy.md` holds instructions "that apply only at `full`".
  It applies at `halts` too, so the module covers `halts` as well (D3, D4), as the entry's "the same at every level" asks.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - bundled-fixes-project-exception-dropped (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- Review: the change adds no `ruling-note-prune` row, no prune list and no ruling-note removal. (D6)
- Test, tier1, `internal/autonomyengine` (new): at `full`, a draft task sharing a module label with a running task is released with `depends_on` naming it.
  A type label shared alone adds no edge, and a parked draft stays draft.
  A project's draft member is released only once every member qualifies. (D8)
- Test, tier1, `internal/autonomyengine` (new): at `full`, an arbiter hand-on with no open option holds the run with a note naming its findings and posts one `[operator] held <slug>:` line.
  A `settle: operator` halt holds the run and posts no further line, and `beam.autonomy` is unchanged. (D10)
- Review: the tidy agent's stencil allows a note removal at `full` within D7's bound, and the upkeep fragment files a dead-code note as `enhancement`. (D7, D9)

## Rulings

<!-- lym:ruling parent-d9d2cd -->
- Ruled by parent on 2026-12-07, on finding F7: Accept the dropped bundled-fixes exception for this run: a task in that project waits for the draft members of its project like any other. Naming the bundled-fixes project in a structured board config key is filed as a note in the autonomy project, not built here. Why: the narrower reading; a new config key widens a closed scope.
<!-- /lym:ruling parent-d9d2cd -->
