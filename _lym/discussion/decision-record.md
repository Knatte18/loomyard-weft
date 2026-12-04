# Decision record — autonomy-levels-rules

## Goal

Make each autonomy level say what it allows, decide what each level lets lym and the orch do in one Go table that the orch's role text and lym's level checks both come from, and let each beam set how soon its notes are triaged, so that under `full` the orch is woken for the notes it builds and never stops to ask.

## Scope

In:

- The level names of beam.autonomy and the migration of the old values.
- The settlement table in `internal/stopclass`, extended from stop classes to the actions lym and the orch take by level.
- Every Go branch on the autonomy level reading its answer from that table.
- The orch's role text, the docs and board views that show the levels, and the glossary, rendered from or checked against the table.
- Triage cadence as per-task beam settings read over a note's board chain, and triage run by every dobby for the notes under its own beam.

Out:

- Go refusals of the orch's board writes by level.
- The intake agent's own work: it stays the prime's, as today.
- What PR-Review, a beam's landing and a raddle split's approval wait for: the operator at every level, as today.

## Decisions

### D1 — The levels are off, halts and full

beam.autonomy takes `off`, `halts` and `full`.
`off` is the old `false`: the orch relays every halt it does not settle.
`halts` is the old `true`: the orch settles every halt and run-level call, and the operator still makes and releases tasks from notes, bar a motif run's Sketch.
`full` keeps its name: the orch never asks the operator, and only a severe halt reaches them.
The template default is `off`.
The level names are declared once, in `internal/stopclass`; beam.autonomy's value constants in `internal/beamsetting/beamsetting.go` and `dobbyengine`'s level type take them from there, and `orchengine`'s own int-typed level is replaced by it.
Every place that shows or writes a level uses the new names:
the status bar toggle steps `off`, `halts`, `full` and writes those values, its bar words read `autonomy-off`, `autonomy-halts` and `autonomy-full` and its labels `auto off`, `auto halts` and `auto full`;
the board files' settings view shows `halts`;
the orch's launch lines and the beam template comment name the new values.

Rationale: `halts` names what the middle level hands the orch, so it no longer reads as full autonomy.

### D2 — Old values migrate by reinterpretation and still read where stamped

A `configreg.Reinterpretation` on the beam module, beside the one that renamed `unattended` to `full`, rewrites `false` to `off` and `true` to `halts`.
`hubreconcile`'s walk applies it the way the `unattended` rename runs today: in the hub base file once per hub behind its marker, in every walked worktree's own beam.yaml and in every board entry's `run_settings`.
A `configreg.Reinterpretation` of its own on the profiles module, beside `dobbyengine.ProfileAutonomyFullReinterpretationID`'s, rewrites run profiles' `run_settings` the same way.
A once-per-machine carry, behind a marker of its own as `carryAutonomyFull` has, rewrites this machine's local beam.yaml files, which are untracked.
Every one of these steps matches `true` and `false` as YAML or JSON booleans as well as text:
today's renames of the worktree file, the run_settings and the local files (`RenameWorktreeValues`, `RenameRunSettingsValues`, `CarryAutonomyFull`) match text alone,
and a layer or a `run_settings` holds the old levels as booleans.
The hub-wide rewrite mails the prime orch once, and the local carry mails it once per machine.
A layer and a `run_settings` admit only the new names after it; a refused old value names the new one as its way forward.
A value stamped before the rename, in a halt notice's `autonomy:` field, a dobby state record or a run's status history, reads `false` as `off`, `true` as `halts` and `unattended` as `full`, through one alias reader in `internal/stopclass`.
The orch's role text says the same for a notice it reads: `true` is settled as `halts`, `false` as `off`, `unattended` as `full`.

Rationale: follows the precedent of `unattended` to `full` and PATTERN-config-layers' reinterpretation rule.
Bound: the alias reader serves stamped records alone; no config layer, `run_settings` or `lym config` set takes an old name.

### D3 — The settlement table decides every level-dependent action

The settlement table in `internal/stopclass` gains action rows beside its stop class rows.
Each action row gives, per level, one verdict:
`orch` (the orch alone, with a why), `operator` (only on the operator's word, the orch proposing or relaying), `held` (nobody takes it: the orch holds the run and posts its `[operator] held` line, which brings the operator to it), `lym` (lym alone, with no ask), `setting` (the layered config key the row names decides, as today) or `none` (nobody takes it at that level).
Each verdict maps to one behaviour at every site that asks the row: a verb run on `operator` acts on the operator's word, and one run on `held` refuses.
Each row also names the level it reads when the level does not read, its most restrictive column:
`full` for the accept row whose `full` cell is `held`, where that fails closed as the Bouncer's bound does today,
and `off` for every other row, the clean accept and the arbiter's budget accept included, as `hubgeom.Autonomy` does today.
The rows and their verdicts at `off`, `halts`, `full`:

| Action | off | halts | full |
|---|---|---|---|
| resume a halted run, rule a circling stop, run a `goto` | operator | orch | orch |
| record a design choice with `lym loom decision add` | operator | orch | orch |
| answer an agent's design question | operator | orch | orch |
| accept a review round with no open BLOCKING finding and a green gate | operator | orch | orch |
| accept a review round over an open BLOCKING finding, a red gate or an input that could not be read | operator | orch | held |
| the arbiter accepts a review round past its spent budget | none | lym | none |
| file a scope change as a board note and let the run finish | operator | operator | orch |
| give a run up with `lym batten cancel` | operator | operator | operator |
| hold a run with `lym tender pause --hold` | orch | orch | orch |
| make and release a darn task from triaged notes | operator | operator | orch |
| make and release a darn task from any other note it can build alone | operator | operator | orch |
| release a draft task | operator | operator | orch |
| move a task in the start queue | operator | operator | operator |
| promote a motif run's Sketch to its raddle run | operator | orch | orch |
| run a Discussion with no operator interview | setting | lym | lym |
| file a raddle proposal at Raddle-Write with no split perch | setting | lym | lym |
| approve a raddle split at a split perch | operator | operator | operator |
| make and release a motif task from a note that needs a Discussion | operator | operator | orch |
| make a project, or set profile `wide` | operator | operator | operator |
| give an entry, when making it or later, a profile or a project whose block or project chain sets beam.autonomy or a triage key | operator | operator | operator |
| set beam.autonomy, in a worktree's beam.yaml or a task's `run_settings` | operator | operator | operator |
| set beam.triage_cadence, beam.triage_types, beam.triage_batch_min or beam.triage_batch_count, in a worktree's beam.yaml or a task's `run_settings` | operator | operator | operator |
| set any other per-worktree config key or `run_settings` key | operator | orch | orch |
| set a hub-wide config key | operator | operator | operator |
| end a pull request's review, or land a beam | operator | operator | operator |
| chase the orch over an unsettled stall | none | lym | lym |
| post a stall still standing after its chase to Slack as severe | none | none | lym |
| list the hub's open issues and start the intake agent on a timer | none | none | lym |

The two `setting` cells name motif.discussion.interactive and loom.raddle.auto_approve.
The existing stop class rows and `stopclass.Settle` keep their verdicts; the severe halt stays the stop's `operator` verdict at `halts` and `full`.
Making an entry with a profile or a project the profile-and-project row covers is that row's action, not a make row's, so the write takes one verdict.
An `operator` cell at `full` is no ask: the orch holds the run or leaves the entry, as its role text says for each.
The row and level sets are closed: a test fails on an action row without a verdict at every level.

Bound: the last config row lets the orch alone set every per-worktree key and `run_settings` key but beam.autonomy and the four triage keys, which only the operator sets at every level, and the row on an entry's profile and project keeps the orch from reaching those keys through a profile or a project, so no write of the orch raises a level or changes when its own notes reach it.
The role text the table renders holds the orch to this bound; no Go refusal enforces it, as Scope leaves the orch's board writes unrefused by level.

Rationale: one table answers the entry's point 4, extending the table the glossary already calls the one table that decides who settles a stop.
The verdicts are today's role text and Go branches made explicit;
what a level allows changes only by the triage cadence of D6 to D9, by the orch making motif tasks at `full`,
and by the bound above on the orch's writes of beam.autonomy and the triage keys, through a key, a profile or a project.

### D4 — Every Go branch on the level asks the table

Each Go site that decides by autonomy level asks the table for its action's verdict and never compares a level itself.
A site whose action the D3 table lacks gets a row in the same table, with today's behaviour as its verdicts, in the same change.
A refusal such a site gives names the table's verdict and its way forward, per PATTERN-refusal-way-forward.

Rationale: a branch that compares levels itself can drift from the table; one that asks it cannot.

### D5 — The role text renders the table; the docs are checked against it

`orchengine.RenderRoleFile` renders the action table into `contracts/orchrole/role-autonomy.md` at one placeholder line when it writes the role's on-demand files, from one markdown renderer in `internal/stopclass`.
The renderer takes each config key's display name from its caller: `orchengine.RenderRoleFile` and the overview test pass names built by `configengine.KeyName` from named constants, so `internal/stopclass` names no key itself.
The role file drops every per-level statement the table now makes, such as what `full` makes and releases and which accepts it refuses, and keeps the how of each action.
The orch-classified severe classes stay one list in the role text, each naming the table row that decides it per level, in place of today's two lists.
`docs/overview.md` carries the same rendered table in its autonomy section, between markers, and a test compares that block with the renderer's output.

Rationale: the orch reads the verdicts from the table itself, and a doc drifting from it fails a test.

### D6 — Triage cadence is four per-task beam settings

Four keys join `beamsetting.TaskKeys`, read over a note's board chain through `dobbyengine`'s one per-task lookup like beam.autonomy:

- beam.triage_cadence: `immediate`, `batch` or `off`; template `batch`.
- beam.triage_types: the type labels triage covers, held as one comma-separated string such as `bug,enhancement` and parsed by one lookup helper in `dobbyengine`; template `bug`.
- beam.triage_batch_min: under `batch`, the minutes a covered note waits from its creation before a line lists it; template 60, at least 1.
- beam.triage_batch_count: under `batch`, the count of fresh covered notes that sends a line before any has waited its minutes; template 10, 0 for no count.

A covered note is an open note, no Sketch and not marked `outsider_text`, holding a type label its triage_types names, whose triage_cadence is not `off`.
A listed note's module labels leave out every type label its triage_types names.
beam.triage_wait_h stays a worktree-wide key: each dobby reads its own worktree's value as the age at which it lists a covered note due, and the orch reads its own worktree's value.
The hub's default beam.yaml takes none of the four, as for every per-task key.
The board files' settings view shows each place's triage_cadence and triage_types beside its autonomy.
The run sets no hub's own value: the operator sets loomyard's triage_types, such as `bug,enhancement`, in the prime's beam.yaml.

Rationale: four scalar keys, triage_types among them as one string, fit the per-task lookup, which returns one string per key; the cadence is independent of the level, as the entry asks.

### D7 — Every dobby triages the notes under its own beam

Triage gets seams of its own, apart from the intake's, and every dobby is wired with them.
A dobby reads the covered notes whose `parent_beam` is its own worktree, each with its level, cadence, types and batch keys read over its chain, and posts its lines to its own worktree's orch alone.
A post never walks to an ancestor orch: it fails while its own orch is not live, and the notes it would list stay fresh for a later tick.
Each dobby keeps its own triage memory in its own state record.
The intake stays with the prime's dobby; an intake conclusion with a fresh covered note under the prime still owes the prime's dobby a line at once, as today.
A beam's dobby starts with no triage memory, so its first triage holds every covered note under its beam, those the prime's dobby listed before included.
At `full` the orch's sweep of Releasing every other note takes a held note, as D9 says;
below `full` a held note waits for the operator, as every note below `full` does today.

Rationale: a beam's orch writes the board only under its beam, so a line listing another beam's notes asks an orch to act where it may not.

### D8 — When a line goes

A fresh note is a covered note outside the held set that no posted line has listed.
A line goes on a dobby tick when one of these holds:

- some fresh note's cadence is `immediate`;
- some fresh note under `batch` has waited its triage_batch_min since its creation;
- the fresh notes, of any cadence, number at least the smallest nonzero triage_batch_count among the fresh `batch` notes;
- an intake conclusion owes a line and a fresh note stands;
- on a probe tick, a listed note outside the held set has waited its dobby's beam.triage_wait_h since its creation and no line listed it due.

A line lists every covered note outside the held set, as today's line lists bug notes, marking each new or due, and the due listing at triage_wait_h keeps today's rule.
A note leaves the fresh set only once its line posts; a failed post is retried on a later tick.
Each recorded tick keeps the set of notes that were covered at it, in place of today's bug notes,
and beside it the set of notes it read on the board whose chain read: every open note whose `parent_beam` is the dobby's worktree, whatever its labels.
A note whose chain did not read at the tick is recorded in each set as the last recorded tick recorded it and is not listed at that tick;
the held set neither gains nor loses it then.
The held set takes a covered note:

- filed since the last recorded tick ended, when the tick starts past the gap bound (`dobbyengine`'s `triageGapBound`) after it;
- at the first triage, every one;
- read at the last recorded tick and not covered at it, such as one filed while its cadence stood at `off` or before its type joined triage_types.

A note the last recorded tick did not read at all, such as one a fetch brought in after that tick, is fresh unless the gap rule or the first triage holds it.

The prime-level full-since and full-left times are dropped.
A state record written before this change counts as no triage yet: the first tick after the upgrade stamps it and holds every covered note.
`immediate` is bounded by the dobby's tick, at most the longer of the dobby's idle ceiling (`dobbyengine`'s `idleCeiling`) and its probe interval (batten's `notice_probe_s`) after the note reaches its board, while the dobby runs and no adopt hold stands.
No new wait loop is added: triage runs within the dobby's existing tick.

Rationale: one rule serves both a hub flooded with notes and a beam that wants each note at once, with no wake per note in the batch case.

### D9 — The level decides what a line asks

A tick that sends lines sends one per level among the listed notes, each stamped with that level, and the table's verdict for making a darn task from triaged notes decides its ask:

- where the verdict is `orch`, the line asks the orch to bundle the notes into darn tasks and release them itself, then report, as today's line does;
- where it is `operator`, the line asks the orch to propose bundles to the operator.

The orch's triage how-to moves from `contracts/orchrole/role-autonomy.md` into an on-demand role file of its own, `contracts/orchrole/role-triage.md` (new), which the role tells the orch to read on any `[dobby triage]` line, at every level.
It covers every type triage_types names, not bug notes alone.
Releasing every other note takes the notes triage does not cover and the covered notes the dobby holds:
the orch cannot tell a held note from one awaiting its line, so it takes a covered note still a note past its own worktree's beam.triage_wait_h, as today's role text does for a bug note.

Rationale: the cadence says when the orch triages, the level what triage may release, as the entry asks.

### D10 — The glossary names the levels and the cadence

`internal/heddleengine/glossary.md` gains and changes these lines:

- **halts**: autonomy's middle level, beam.autonomy `halts`, in which the orch settles every halt and run-level call and the operator still makes and releases tasks from notes, bar a motif run's Sketch. Never: on, true.
- **settlement table**: the one table in lym that decides, per stop class or action and autonomy level, whether lym, the orch or the operator settles the stop or takes the action. Never: rule book, policy.
- **triage cadence**: when a beam's notes reach its orch for triage, at once or in batches, set by beam.triage_cadence. Never: triage interval.

Rationale: the design adds two terms and widens one.

### Added after Discussion (parent, 2026-12-04): Halts keeps run-level design calls with the orch

Decision: At halts the orch keeps lym loom decision add and answering an agent's design question, as true does today; 'the operator still decides releases and design' means board-level design: which notes become what work. Drop the Open risks line for F12.

Rationale: The operator asked for clearer names and rules, not to take run-level calls back from the orch; a halts orch that cannot answer a run's design question would stall every run.

### Added after Discussion (parent, 2026-12-04): Full makes motif tasks and projects from notes that need a Discussion

Decision: At full the orch makes a motif task from a note that needs a Discussion, and promotes the resulting Sketch to raddle and releases its split, without asking. Split the D3 row so the motif-task cell is orch at full; setting profile wide stays as the writer judges. Drop the matching Open risks and Rejected alternatives lines.

Rationale: Operator, 2026-12-04: full must be full, it can run overnight and fix every note itself, never stopping to ask; the glossary's full autonomy never asks the operator.

### Added after Discussion (parent, 2026-12-04): Queue moves stay the operator's at every level

Decision: For F2, the D3 row 'move a task in the start queue' is operator at off, halts and full, as orch-role.md has it today.

Rationale: The operator has kept queue order as their own call; nothing in the entry asks to change it.

### Added after Discussion (arbiter, 2026-12-04): At halts the orch keeps the run-level design calls

Decision: At `halts` the orch alone records a design choice with `lym loom decision add` and answers an agent's design question, as `true` lets it today: D3's rows "record a design choice with `lym loom decision add`" and "answer an agent's design question" stay `operator`, `orch`, `orch`. The "design" the operator keeps at `halts` is the design that makes or shapes tasks from notes: Discussions and motif tasks, projects and profile `wide`, as D3's rows already give the operator. Drop the Open risks bullet that asks whether "design" at `halts` covers run-level design calls, and the matching Question ledger line Q13 reads as settled by this decision.

Rationale: The board entry's Idea defines `halts` as the level where "the orch settles halts and run-level calls, the operator still decides releases and design": a design call made inside a running task is a run-level call, so the entry gives it to the orch. D1 says `halts` is the old `true`, and D3's rationale says its verdicts are today's role text made explicit, so narrowing `halts` below `true` would change what the renamed level allows, which the entry does not ask for.

### Added after Discussion (arbiter, 2026-12-04): At full the orch makes a motif task from a note that needs a Discussion

Decision: Split D3's row "make a motif task or a project, or set profile `wide`" into two rows: "make and release a motif task from a note that needs a Discussion" with verdicts `operator`, `operator`, `orch`; and "make a project, or set profile `wide`" with verdicts `operator`, `operator`, `operator`. The motif task's Discussion then runs with no operator interview, as D3's Discussion row already gives lym at `full`. Drop the Open risks bullet that asks whether the orch at `full` may make a motif task, change the Rejected alternatives line "Letting `full` make motif tasks or projects" to "Letting `full` make projects or set profile `wide`: a project spans several tasks and `wide` is a resource choice, which the entry does not hand to `full`", and add both new rows' cells to the D3 acceptance criterion's list of checked rows.

Rationale: The board entry's point 2 says `full` must be full: the orch "builds every buildable note itself, never stopping to ask". A note that needs a Discussion is buildable at `full` without the operator, since D3 already runs its Discussion with no interview and lets the orch promote the Sketch to its raddle run; holding the note for the operator would be stopping to ask. The entry names no project or profile change for `full`, so those stay the operator's, as the review finding's own fix proposes.

## Constraints

- PATTERN-leaf-packages: `internal/stopclass` imports only the standard library and does no I/O; the action rows, the level names, the alias reader and the markdown renderer all fit that, the renderer taking key names from its caller.
  Its background paragraph changes to say the package holds the levels and the table for stop classes and actions alike.
- PATTERN-config-layers: the rename ships a `configreg.Reinterpretation` on the beam module and one on the profiles module, applied only by `hubreconcile`'s walk, and a once-per-machine carry of local beam.yaml files run from the same walk; the four triage keys are read only through `dobbyengine`'s per-task lookup, and the background's list of per-task beam settings names them.
- A machine running an older build refuses `off` and `halts` in a hub file once a newer machine's walk writes them, as it refused `full` before; `configengine.RefusalOfNewerBuild` marks that as build skew, with the current binary as the way forward.
- PATTERN-landing and PATTERN-github-auth: a pull request's review ends only on the operator's word at every level, so its row is `operator` throughout.
- PATTERN-daemon-wakeups: triage adds no wait; it rides the dobby loop's tick.
- PATTERN-hub-events: each triage line is recorded as today's is, from the dobby's choke point.
- PATTERN-tolerant-records: the triage memory's new fields are read tolerantly and written through `internal/state`.
- PATTERN-config-key-names: messages and docs name the keys in full through `configengine`'s key-name helper.
- PATTERN-stencil-ownership: the role files stay embedded and rendered by `orchengine.RenderRoleFile`; only the placeholder's table is filled at render time.

## Auto-mode assumptions

Picked without the operator: the name `halts` (D1), the verdicts of D3, the cadence keys and their template values (D6), triage below `full` asking for proposals (D9), and no Go refusal of the orch's board writes by level (Scope).

## Open risks

None.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - parent-design-at-halts-run-level-calls (class consistency, severity MEDIUM, open in rounds 1, 2)
  - parent-full-motif-task-from-note (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - stalewalk-board-clean-assertion-narrowed (class consistency, severity MEDIUM, open in rounds 1)
  - triage-old-record-seen-sets-kept (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1, D2: a hub whose base beam.yaml, a worktree beam.yaml, a machine-local beam.yaml, a board entry's `run_settings` and a run profile hold `true` and `false` reads `halts` and `off` after one walk, and the hub-wide rewrite mails the prime orch once and the local carry once per machine; a second walk changes nothing. Test, at the lowest tier that drives `hubreconcile`'s walk.
- D1: the toggle steps `off`, `halts`, `full` and writes those values, and the board files' settings view shows `halts`. Test, at the tier of the existing `beamcli` and `hubgeom` toggle and view tests.
- D2: a layer or `run_settings` holding `true` is refused with a way forward naming `halts`, tested at tier0 in `configengine` or `beamsetting`; a halt notice or dobby state stamped `true`, `false` or `unattended` reads as `halts`, `off` or `full`, tested at tier0 for the alias reader.
- D3: every action row has a verdict at every level and one unread level, its most restrictive column, `full` for the accept row whose `full` cell is `held` and `off` for every other row; the verdicts of the accept, arbiter budget, queue-move, motif-task, project, profile-and-project, beam.autonomy, triage-key, raddle, Discussion and severe-post rows match D3's cells. Test, tier0 in `internal/stopclass`.
- D4: the circling accept at `full` over an open BLOCKING finding or an input that could not be read is refused with the table's `held` verdict in its message, and accepted at `halts` and, on the operator's word, at `off`; the arbiter's budget accept is allowed at `halts` alone, where its row reads `lym`; an unread level refuses the accept over an open BLOCKING finding, a red gate or an input that could not be read. Test, at the tier of the existing `loomcli` circling and `arbiterstop` tests.
- D5: the rendered role file holds the table the renderer produces, and the overview block equal to it passes while a changed cell fails. Test, tier0.
- Review: `contracts/orchrole/role-autonomy.md` holds no per-level statement the table makes, keeps one severe-class list naming its rows, names the levels `off`, `halts` and `full`, and says a notice stamped `true`, `false` or `unattended` is settled as `halts`, `off` or `full`.
- Review: `docs/overview.md`, `README.md`, the beam template comments and `contracts/orchrole/orch-role.md` name the new levels and the four triage keys; no doc names `true` or `on` as a level outside a statement of the migration.
- Review: the change description says that a hub below `full` now receives triage lines asking for proposals, and that beam.triage_cadence `off` stops them.
- D6, D7: a beam's dobby lists only covered notes under its own beam and posts to its own orch; a note whose type triage_types omits, or whose cadence is `off`, is never listed; with the beam's orch down the post fails, no other orch receives it, and a later tick with the orch live lists the notes. Test, at `internal/dobbyengine`'s lowest fitting tier.
- D8: under `immediate` one note posts a line on the next tick; under `batch` a note posts none before its minutes and one after; the count posts a line before any note's minutes; a listed note reaching beam.triage_wait_h posts a due line on a probe tick with no fresh note; a held note triggers no line; a failed post retries and lists each note once. One broad test, same tier.
- D8: a note filed while its cadence stood at `off`, across a gap past the bound, or before the upgrade's first tick is held and never listed; a covered note whose chain fails to read at one tick is neither listed nor held then and is not held after; a note first read after a tick dated later than its creation is fresh. Same broad test.
- D9: a tick with notes at `full` and at `halts` posts two lines, the `full` one asking for release and the `halts` one for proposals, each stamped with its level. Same broad test.
- Review: `contracts/orchrole/role-triage.md` (new) holds the triage how-to for every covered type, and `contracts/orchrole/orch-role.md` tells the orch to read it on any `[dobby triage]` line.
- Review: `internal/heddleengine/glossary.md` holds the D10 lines.

## PATTERN changes

- `PATTERN-autonomy-table` — adds: Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table; Go branches ask it and the orch's autonomy text renders it. (test)

## Notes for the plan writer

- The `unattended` rename (`internal/dobbyengine/reinterpret.go`, `internal/hubreconcile/reinterpret.go`) is the template for D2.
- Today's triage runs through the prime's intake seam on the dobby's deps, which D7 splits.
- Level branches the exploration found, a head start for D4: the budget accept in `internal/arbiterstop`, the circling and fix-review accept refusal and the Bouncer's bound in `internal/loomcli`, the driver's operator-only escalation in `internal/sheddriver`, the severe posts and chases in `internal/dobbyengine/severe.go`, the intake gate, `loomengine.ApplyAutonomy`, and the Slack, drift and pawl wiring that reads whether autonomy is on.
