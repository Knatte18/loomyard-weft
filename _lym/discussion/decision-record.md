# Decision record — full-triage-agent

## Goal

Under full autonomy, a `[dobby triage]` line no longer wakes the orch.
The dobby starts a cold one-shot agent, the triage agent, on the line's notes.
The agent bundles them into darn tasks by the orch's triage rules and releases each task that waits on nothing, or sets `triage_skip` with its reason on a note that is not for now.
A board guard keeps it to its line's notes and to darn tasks.
What it cannot settle, and every failure to start or finish it, goes on to the orch as the line it took.
Its calls reach the event record with their why, and the orch reads them in the digest and may override them.
Below `full` nothing changes.

## Scope

In:

- `internal/dobbyengine`: the triage agent's start, in-flight state, conclusion and hand-on, beside the triage step and the piecer.
- `internal/beamcli`: the triage agent's seams, wired as the piecer's are.
- `internal/stopclass`: three new action rows.
- `internal/boardengine` and `internal/boardcli`: the triage strand's guard and its listing reader.
- `internal/agentname`, `internal/agentconfig`: the `triage` role.
- `internal/hubevents`: the triage role among the deciding callers.
- Config: two worktree-wide beam keys.
- Stencil `contracts/stencils/beam/beam-template-triage-agent.md` (new).
- Orch texts `contracts/orchrole/role-autonomy.md` and `contracts/orchrole/role-triage.md`; glossary `internal/heddleengine/glossary.md`; `docs/overview.md`.

Out:

- Triage below `full`: lines stamped `off` or `halts` still go to the orch for proposals.
- The orch's own Releasing notes sweep of uncovered notes and draft tasks, bar the rule D7 adds that it leaves a skipped note.
- What reaches Slack: `slack-action-lines-only` owns that; the triage agent posts nothing to Slack.
- The `triage_skip` field itself, its upsert key and the dobby's exclusion of skipped notes: they exist already.

## Decisions

### D1 — The dobby starts a triage agent for a line at `full`

Where `postTriage` would post a line at a level whose triage-agent-start row reads `lym`, the dobby starts one triage agent on that line's notes instead of posting it.
The line's listed notes, with their new and due marks, are the agent's listing, and the dobby records the line as a `triage` hub event at the start, as it does for a posted line.
A dobby runs at most one triage agent at a time, counting an agent whose hand-on line is still owed.
While one is in flight, a line at `full` does not go: its notes stay fresh, and an owed line keeps `LineOwed`, so the first tick after the conclusion sends it.
The notes the line marks new enter the seen set and leave the held set, and the due ones enter the due-listed set, only once the agent settles or its hand-on line posts,
the notes the agent skipped included.
When the start fails, or a seam is missing, the dobby posts the line to the orch as today, so no line is lost.
Lines at `off` and `halts` go to the orch unchanged.
The in-flight agent is kept in the dobby's state record, so a restarted dobby concludes it.

Bound: the agent takes only a line the dobby would have posted at `full`, and only its notes.
One agent per dobby keeps two agents from bundling the same notes.
The orch's Releasing notes sweep may still take a listed note past `beam.triage_wait_h` while the agent runs.
The board's write lock orders the two writes.
When the orch writes first, D5 refuses the agent's later write, since its note no longer loads as a note, and the agent reports that note `gone`.
When the agent writes first, the orch's sweep, which reads each candidate with `lym board get`, finds a task or no entry where the note was:
it sets the `depends_on` of a draft task the agent left and releases it, a task in a live project through that project, as it does any draft task, and passes over a released one.

Rationale: the operator asked (creel #5825) that cold one-shot agents with a fitted model replace waking the orch for triage, and the piecer already set that shape for run notices.

### D2 — Model, deadline and role

`beam.triage_agent` is the triage agent's model-spec, `sonnet` by default, read at each start and resolved through the registry as `beam.piecer` is.
`beam.triage_agent_timeout_min` bounds one agent's run, 20 by default with a floor of 1, its waits at a usage limit not counted, as the piecer's deadline is.
Both are worktree-wide keys, left out of a run's settings and out of the landing's config-change notice, as the piecer's keys are.
The agent's session has the role `triage` in `agentname` and `agentconfig`, and runs in the dobby's worktree through the cold-agent spawn path the piecer uses.

Rationale: a batch of bug, enhancement and feature notes asks for grouping by package and judging what a darn run can build, which is more than the piecer's single stop, so the default is Sonnet, not Haiku.

### D3 — Settlement table rows

`internal/stopclass` gains three action rows, `none` at `off` and `halts` and `lym` at `full`, answering at `off` when the level does not read, like the piecer rows:

- `triage-agent-start`: start a cold triage agent for a `[dobby triage]` line in place of the orch; what it cannot settle goes on to the orch.
- `triage-agent-darn`: a triage agent makes darn tasks from its line's notes and releases each one that is in no project or in a done project and waits on nothing.
- `triage-agent-skip`: a triage agent sets `triage_skip` with its reason on a note of its line.

`darn-from-triage` keeps `orch` at `full`: the orch still takes a line the agent hands on, and the line's ask keeps reading from that row.
The agent's prompt lists only the verbs whose row gives them to `lym` at the line's level, as the piecer's does.

Rationale: `PATTERN-autonomy-table` puts every such call in the settlement table, and the piecer seated its verbs as one row each.

### D4 — What the agent does

The stencil `contracts/stencils/beam/beam-template-triage-agent.md` (new) opens the agent with its listing, the verbs D3 opens and its report path.
It follows the full-stamped rules of `contracts/orchrole/role-triage.md`:

- read each listed note with `lym board get`, and skip one that is no longer a note, carries `outsider_text` or is parked;
- group the notes by the package their work touches, one group per note;
- a group of two or more notes, or one holding a note the line marks due, becomes one task, made in one write:
  `lym board merge` keeping one note, its `upsert` turning the kept note into kind `task` with recipe `darn`, profile `light` for one note or `solid` for a bundle, priority `normal`, body, labels and project,
  and naming the task's status: null to release it when the release rule below allows, which the board honours for this write as D5 states, and `""` to leave it draft;
  a create write that names no status reads as a release, so the board refuses it for a task in a live project;
- set no `depends_on`: the orch's Releasing notes pass sets it on every task the agent leaves draft;
- test each task for release by the `depends_on` rule of Releasing notes in `contracts/orchrole/role-autonomy.md`, read from `lym board list`:
  the task waits on nothing when no running or released task carries one of its module labels and none of its notes waits on another board entry;
- keep the task in the kept note's project or a merged note's project;
- release, in that same write, a task that waits on nothing and is in no project or in a done project;
  leave every other task draft with status `""`, a task in a live project included, also one a merge moves into a live project through a removed note's project (`Store.MergeTasks`, `internal/boardengine/store.go`),
  for the orch's Releasing notes pass to set its `depends_on` and release it;
- give every write a `why` naming the notes and the rule;
- set `triage_skip` on a note it leaves out because it needs much manual input from the operator or is not for now, the reason opening `triage agent <date>:`;
- leave any other note to wait for a later line.

It never makes a motif task, a project or a raddle split, never sets profile `wide`, never takes a note its line does not list, never posts to Slack or opens a line with `[operator]`, and never edits a file but its report.

It ends by writing its report, YAML, then ends its turn:

- `verdict`: `settled`, or `escalate` to hand the line to the orch;
- `why`: one or two sentences;
- `notes`: each listed note with its outcome, `task <slug>`, `skipped`, `waits` or `gone`;
- `question`: on `escalate`, the question for the orch, options listed, the recommended one first.

It escalates when it doubts a note's grouping or whether a darn run can build it, when a note needs a Discussion, a project or the view across runs beyond the release test, or when a write it needs is refused.
Three refusals it settles itself, by the way forward each names:
a listed note that no longer loads as a note, which it reports `gone`,
a note that carries `outsider_text`, which it leaves out of the bundle and reports `waits`,
and a release of a task in a live project, which it writes again with status `""`.
Tasks it already made stay as they are on an escalate; the report names them.

Rationale: the triage rules are the orch's today and stay one set; the agent applies them to one line, and what needs the orch's view goes back to it.

### D5 — The board guard of the triage strand

At the start the dobby writes the triage record: the agent's full strand name and its listing's slugs, a file in the dobby's geometry, removed at the conclusion.
A board opened by a session of the `triage` role reads that record, as the intake strand's board reads the intake record.
The guard judges the net change from the loaded board under the write lock, and the triage strand may make only two kinds of write:

- A create write turns exactly one note of its listing, loaded as a note, not parked and without `outsider_text`, into a task, in a `merge` or an `upsert`.
  The task has recipe `darn` and profile `light` or `solid`; its body, labels and status may change, and its project may stay or take the project of a note the write removes.
  The write may remove other notes of the listing, each loaded as a note without `outsider_text`, as the merge folds them in.
  A write whose created task carries `outsider_text` is refused, with the way forward to leave the marked note out of the bundle and report it `waits`.
  A write that names a listed note no longer loaded as a note is refused, with the way forward to report that note `gone`.
  The changes a merge, a kind change and a release make by themselves pass too:
  the task's `issues` grown by the removed notes' issues (`Store.carriedIssues`, `internal/boardengine/merge.go`);
  its `priority` cleared, since a task carries none (the task-priority refusal in `internal/boardengine/task.go`);
  the `order` of a project that named a removed listed slug, rewritten to name the kept slug in its place (`Store.mergeOrders`, `internal/boardengine/merge.go`);
  and the `released` stamp a null status sets on the task it releases (`stampReleases`, `internal/boardengine/queue.go`).
  The guard's field diff does not compare `created`, which a merge may move, since `replayFields` holds no such field.
  It may release the task it creates, by a null status, only when that task is in no project or in a done project.
  The board passes that task's slug to `applyDraftRule` as released, as it does for a raddle promote in the `Board` write path (`internal/boardengine/board.go`),
  for the triage strand's create write alone, and only when the task's status after the write is nil.
  A status the write sets to `""` or to `draft` keeps the task draft: `ApplyPatch` stores `""` as a set empty status, not nil, and `applyDraftRule` drafts it.
  A note's loaded status is nil, so a create write that names no status leaves it nil and reads as a release.
  The guard then refuses the write if the task it releases sits in a live project, with the way forward to name status `""` and leave the task draft.
  That the released task waits on nothing, D4's release test, is a prompt rule the guard does not check; the orch overrides a release it disagrees with through the digest.
- A skip write sets `triage_skip` on a note of its listing whose loaded `triage_skip` is empty, and changes nothing else.

Every other change is refused with a way forward naming the two writes:
an entry outside the listing, bar the project `order` a merge rewrites, a remove with no task created in the same write, a removed note carrying `outsider_text`, a release of a task the write did not create, a project release, a project cleared or set to one no removed note had, a `depends_on` set, another recipe or profile, `run_settings`, `account`, a `priority` set rather than cleared, `front`, `lane`, an `order` change beyond the merge's own rewrite, and a rename.
A strand the record does not name writes nothing, with the way forward to end the strand.
`checkTaskCreation` lets the strand the record names create tasks; every other run agent stays refused.

Bound: the guard lets through only darn tasks made from notes the dobby listed, with no `depends_on`, each released only in the write that made it and only outside a live project.
That a released task waits on nothing is the prompt's rule, which the orch overrides through the digest.
No task the triage strand creates carries `outsider_text`, so none it releases does.
A note the orch took first is gone or a task when the agent's write lands, so that write is refused, never doubled, and a draft the orch made is never released by the agent.

Rationale: the entry asks for a board guard that keeps the agent to its batch's notes, and the intake guard already judges a cold strand's net change against its record.

### D6 — Conclusion, hand-on and the event record

The triage agent's conclusion runs in a dobby step of its own each tick, as `piecerStep` does, not inside the triage step that an adopt hold skips.
The dobby concludes the agent on the tick its report reads, or at its deadline, then stops its strand and removes its triage record.

- `settled`: the dobby records one `lym-settle` event, actor the triage agent, whose text names each task made with its notes, each note skipped and each note waiting.
  It reaches the orch in the `[dobby report]` mail while `beam.orch_wake_batched` lists `lym-settle`, and otherwise at once as a line opening `[dobby triage-agent]`.
  The settle has no run slug, so its delivery is judged at the line's level, which the dobby keeps in the in-flight state:
  the level `postTriage`'s per-level loop holds for the line it would have posted (`internal/dobbyengine/triage.go`), which D1's start condition makes `full`.
  `Triage.Level`, the dobby's own worktree level, is not that level, since `postTriage` groups notes by each note's chain level.
  The delivery decision asks `stopclass.Decide(stopclass.ActionOrchWake, ...)` with that level, in place of the `Report.Level(slug)` read `deliversBatched` makes (`internal/dobbyengine/reportflush.go`).
  The settle event carries no slug and names the dobby's worktree as its beam, so the report flush holds it in scope, as it holds every slug-less event whose beam names the worktree.
- `escalate`, an unreadable report, or the deadline: the dobby owes the orch the line it took, re-rendered over the listed notes `covered()` still selects.
  When the hand-on posts, every note the line marked new enters the seen set and leaves the held set, the notes the agent skipped included, as on a settle.
  So a skip the orch clears, while the agent is in flight or later, finds the note seen and not held, and `postTriage` lists it on the next line that goes;
  `advanceTriage` would otherwise hold a covered note outside the seen set that the last tick read uncovered (`internal/dobbyengine/triage.go`), and `postTriage` lists no held note.
  The line ends with the tasks the strand made and the notes it removed, read from the board against the listing, and with the agent's question or reason.
  It is posted on each tick until it posts, a failure logged once per episode, as today's lines are while the orch is not live.

The triage agent's board writes are recorded as board-write events with its strand as actor and their why, as every strand's are.
`internal/hubevents` counts the `triage` role among its deciding callers, so those writes and the settle land in `digest.md`.

Bound: no line at `full` is dropped; each ends as a settle the orch reads or a line the orch takes.

Rationale: the operator's decision that one-shot agents write their why to the event record and the orch reads a digest and may override.

### D7 — The orch's texts

- `contracts/orchrole/role-autonomy.md`, Who takes each call at full: the triage row's seat becomes the triage agent, a cold agent the dobby starts per line, model key `beam.triage_agent`.
  A paragraph after the piecer's says what the triage agent takes, what it hands on, and how its settle reaches the orch as `[dobby triage-agent]` or in the `[dobby report]` mail.
  The Releasing notes sweep leaves a note whose `triage_skip` holds a reason, until the reason is cleared.
- `contracts/orchrole/role-triage.md`: at `full` a `[dobby triage]` line reaches the orch only as a triage agent's hand-on, with its question or reason, and the orch settles it by the same full-stamped rules.
  The orch reads the triage agent's calls in the digest and overrides one it disagrees with: clears a `triage_skip`, or changes, holds or folds back a task the agent made.
  A note whose skip is cleared comes back on the next line that goes, or in the Releasing notes sweep once past `beam.triage_wait_h`.
- `docs/overview.md`: the triage agent beside the piecer, with its keys, rows, guard and hand-on.

Rationale: the seating table already says "you, until a triage agent takes it"; this task is that agent.

### D8 — Glossary line

`internal/heddleengine/glossary.md` gains:

- **triage agent**: the cold agent the dobby starts under full autonomy for a `[dobby triage]` line, which bundles the line's notes into darn tasks and releases each that waits on nothing, or marks a note `triage_skip`, and hands the rest to the orch. Never: triage fork, triage bot.

Rationale: the term is new and names a role the orch and the operator talk about.

### Added after Discussion (parent, 2026-12-05): The triage agent leaves its tasks draft; the orch sets depends_on and releases

Decision: Take F1's path (c), which is F6's choice (2). The triage agent bundles its batch's notes into draft darn tasks and sets no depends_on and no release. The orch sets each task's depends_on and releases it in its Releasing notes pass. Drop the release from D3's triage-agent-darn row, from D4, from D5's create write and from the Goal; D5 no longer has a release to refuse. Align D4, D5, the Goal, the Auto-mode assumption on depends_on and the boardengine acceptance row with this.

Rationale: The entry's operator decisions (2026-12-05) keep overlap and depends_on with the orch, and F1 shows the board drafts a task made from a note even when the same write sets a null status, so the agent cannot release without a board change. Path (c) needs no board change and is the narrower reading at full autonomy.

### Added after Discussion (parent, 2026-12-05): A create write refuses a removed note carrying outsider_text

Decision: Take F2's fix. In D5's create-write bullet, every note the write removes must be loaded without outsider_text, as the kept note must, and a write whose created task carries outsider_text is refused, with the way forward to leave the bundle a note. D5's Bound states that no task the agent creates carries outsider text. The boardengine acceptance criterion's refused list adds a merge that removes a listed note carrying outsider_text.

Rationale: Store.MergeTasks carries a removed entry's outsider_text onto the kept entry, so checking the kept note alone lets an outsider-marked task through. The fix keeps the guard whole within the entry's scope.

### Added after Discussion (arbiter, 2026-12-05): The orch keeps depends_on; the triage agent releases only a task that needs none

Decision: Settles F6 and the Open risks question by the board entry's Operator decisions (2026-12-05), which keep overlap and depends_on with the orch, read with its Idea, which has the agent release darn tasks. The triage agent never sets depends_on. In the create write it releases a task, by a null status, only when the task is in no project or in a done project and the depends_on rule of Releasing notes in contracts/orchrole/role-autonomy.md would name no entry: no running or released task carries one of the task's module labels, and none of its notes waits on another board entry. Every other task it makes stays draft with an empty depends_on, and the orch's Releasing notes pass, which already takes every draft task, sets its depends_on and releases it. The writer aligns the record with this: the Goal says the agent releases each task that waits on nothing; D3's triage-agent-darn row text says the same; D4's create-write bullet drops depends_on from the upsert, its depends_on bullet becomes the release test above read from lym board list, and its release bullet names that test; D5's create write no longer lets depends_on change and lists a depends_on set among the refused changes, its release clause and Bound naming the test as a prompt rule the orch overrides through the digest; the Auto-mode assumption that the agent sets depends_on and the Open risks entry are removed; the boardengine acceptance criterion's refused list gains a create write that sets depends_on. F1's path (a), the one-write release through the released slug the board passes, stays for the tasks the agent releases.

Rationale: The entry's dated operator decision names overlap and depends_on as the orch's, so the agent setting them under the orch's later override contradicts it; the Idea, which is not an operator decision but is the entry's design, has the agent release. Releasing only tasks the depends_on rule leaves empty keeps both: the agent makes no depends_on call, the orch's existing pass releases every draft task with its depends_on, and a line of independent notes still settles without waking the orch. This narrows D4 and widens nothing.

### Added after Discussion (parent, 2026-12-05): Path (c) stands: the arbiter's one-write release is withdrawn

Decision: Settles F12 by its choice (2). The entry 'The triage agent leaves its tasks draft; the orch sets depends_on and releases' stands. The entry 'The orch keeps depends_on; the triage agent releases only a task that needs none' is withdrawn: the triage agent releases no task and sets no depends_on, and every task it makes stays draft for the orch's Releasing notes pass. The writer drops the release from the Goal, D3, D4, D5, the Constraints bullet and the boardengine acceptance pass row, folds the outsider_text entry into D5, and F10 lapses.

Rationale: Two added entries conflict and only the parent withdraws one. Path (c) is the narrower reading at full autonomy, needs no board status signal for a release, and keeps depends_on and release with the orch as the entry's operator decisions (2026-12-05) say.

## Constraints

- `PATTERN-autonomy-table`: every branch on who takes triage asks `stopclass`; no Go code tests the level itself.
- `PATTERN-engine-parity`: the `triage` role gets on every engine what it gets on another, and the shuttle parity test covers it, as the piecer's landing added.
- `PATTERN-refusal-way-forward`: each guard refusal names its way forward, tested by one broad guard test.
- `PATTERN-hub-events`: a failed event write never fails the triage step or the conclusion.
- `PATTERN-lym-files`: the triage record and the report live under `.lym`, named through the dobby's geometry.
- `PATTERN-file-length`: `internal/dobbyengine/piecer.go` and `internal/dobbyengine/triage.go` stay under the cap; the triage agent's code goes in its own file.
- The existing promote guard on a discussed note, `checkDiscussedPromotion`, still applies to the triage strand.
- The board drafts a note made a task with an empty status, even when the same write sets a null status:
  `applyDraftRule` in `internal/boardengine/draft.go` skips only a slug the write passes as released.
  `TestDraftStatus` in `internal/boardengine/draft_test.go` pins it with the row "a note upserted to a task with a null status reads draft";
  its row "a merge whose set_status sets null releases a task" seeds a task that already exists.
  So the one-write create and release of D4 needs the released slug D5 has the board pass.

## Auto-mode assumptions

- Placing a no-project task in the hub's bundled-fixes project is left to the orch, since that project is named only in heddle rules the guard cannot read.
- No context cap on the agent's launch: the 100k cap was set for Haiku workers.
  Commit `a90c39829` ("Cap the piecer session's context at its launch") states that "Haiku workers are to stay under 100k tokens of context",
  and `piecerContextCap` in `internal/dobbyengine/piecer.go` is the cap it set.

## Open risks

None.

## Acceptance criteria

- tier0, `internal/dobbyengine`, one broad test over the triage step and the conclusion step with stand-in seams (D1, D2, D6):
  a line at `full` starts one agent, records a `triage` event and posts nothing to the orch;
  a second line while it is in flight does not go, and `LineOwed` stays set;
  a `settled` report records a `lym-settle` event whose actor is the triage agent, marks the notes seen and removes the triage record;
  a `settled` report while `beam.orch_wake_batched` lists `lym-settle` records a batched event and posts no line;
  an `escalate`, an unreadable report and the deadline each owe the orch the line, ending with the tasks made and the reason, leaving out a note now skipped;
  after an escalate whose agent skipped a note, a cleared skip lists that note on the next line;
  a skip cleared while the agent is in flight lists the note on the next line after the conclusion;
  a hand-on post that fails is retried on the next tick and the notes stay unseen until it posts;
  a failed start posts the line as today;
  a line at `halts` goes to the orch unchanged;
  a restarted dobby concludes an in-flight agent from its state.
- tier0, `internal/boardengine`, one broad table test of the triage strand's guard (D5):
  a merge that edits the kept listed note in no project into a darn task with a null status passes and leaves the task released, not draft;
  a merge that keeps a prioritised listed note and removes a listed note that holds issues and is named in a project's order passes;
  a single-note upsert to a darn task in a live project with status `""` passes and reads draft, and a `triage_skip` on a listed note passes;
  refused with a way forward: an unlisted note, a bare remove, a create write in a live project that names no status, a create write that sets `depends_on`, a merge that removes a listed note carrying `outsider_text`, a release of a task the write did not create, a project release, a cleared project, recipe `motif`, profile `wide`, a promote of an `outsider_text` or parked note, a skip over a set reason, and a strand the record does not name;
  `checkTaskCreation` passes the named strand and still refuses a run agent.
- tier0, `internal/stopclass`: the three rows read `none`, `none`, `lym` and render in the table (D3).
- tier0, `internal/hubevents`: an event whose actor is a `triage` strand is important (D6).
- tier0, the dobby's config test: `beam.triage_agent` defaults to `sonnet` and `beam.triage_agent_timeout_min` to 20 with floor 1 (D2).
- Review: `contracts/stencils/beam/beam-template-triage-agent.md` (new) states D4's steps, the one-write create and release, the status every create write names, the release test, the never-list, the escalation cases and the report keys (D4).
- Review: `contracts/orchrole/role-autonomy.md` seats triage on the triage agent with `beam.triage_agent` and names `[dobby triage-agent]`, and its Releasing notes sweep leaves a skipped note, and `contracts/orchrole/role-triage.md` says a line at `full` arrives only as a hand-on and how the orch overrides (D7).
- Review: `docs/overview.md` describes the triage agent's keys, rows, guard and hand-on (D7).
- Review: `internal/heddleengine/glossary.md` holds D8's line (D8).
