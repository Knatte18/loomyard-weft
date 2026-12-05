# Decision record — full-triage-agent

## Goal

Under full autonomy, a `[dobby triage]` line no longer wakes the orch.
The dobby starts a cold one-shot agent, the triage agent, on the line's notes.
The agent bundles them into darn tasks and releases them by the orch's triage rules, or sets `triage_skip` with its reason on a note that is not for now.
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
- The orch's own Releasing notes sweep of uncovered notes and draft tasks.
- What reaches Slack: `slack-action-lines-only` owns that; the triage agent posts nothing to Slack.
- The `triage_skip` field itself, its upsert key and the dobby's exclusion of skipped notes: they exist already.

## Decisions

### D1 — The dobby starts a triage agent for a line at `full`

Where `postTriage` would post a line at a level whose triage-agent-start row reads `lym`, the dobby starts one triage agent on that line's notes instead of posting it.
The line's listed notes, with their new and due marks, are the agent's listing, and the dobby records the line as a `triage` hub event at the start, as it does for a posted line.
A dobby runs at most one triage agent at a time, counting an agent whose hand-on line is still owed.
While one is in flight, a line at `full` does not go: its notes stay fresh, and an owed line keeps `LineOwed`, so the first tick after the conclusion sends it.
The notes the line marks new enter the seen set, and the due ones the due-listed set, only once the agent settles or its hand-on line posts.
When the start fails, or a seam is missing, the dobby posts the line to the orch as today, so no line is lost.
Lines at `off` and `halts` go to the orch unchanged.
The in-flight agent is kept in the dobby's state record, so a restarted dobby concludes it.

Bound: the agent takes only a line the dobby would have posted at `full`, and only its notes.
One agent per dobby keeps two agents from bundling the same notes.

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
- `triage-agent-darn`: a triage agent makes darn tasks from its line's notes and releases each one that is in no project or in a done project.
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
  `lym board merge` keeping one note, its `upsert` turning the kept note into kind `task` with recipe `darn`, profile `light` for one note or `solid` for a bundle, `depends_on`, body, labels and project,
  and its `set_status` releasing it when the release rule below allows;
- set `depends_on` by the `depends_on` rule of Releasing notes in `contracts/orchrole/role-autonomy.md`, read from `lym board list`;
- keep the task in the kept note's project or a merged note's project;
- release a task in no project or in a done project in that same write; leave a task in any other project draft, for the orch's Releasing notes pass to release through its project;
- give every write a `why` naming the notes and the rule;
- set `triage_skip` on a note it leaves out because it needs much manual input from the operator or is not for now, the reason opening `triage agent <date>:`;
- leave any other note to wait for a later line.

It never makes a motif task, a project or a raddle split, never sets profile `wide`, never takes a note its line does not list, never posts to Slack or opens a line with `[operator]`, and never edits a file but its report.

It ends by writing its report, YAML, then ends its turn:

- `verdict`: `settled`, or `escalate` to hand the line to the orch;
- `why`: one or two sentences;
- `notes`: each listed note with its outcome, `task <slug>`, `skipped`, `waits` or `gone`;
- `question`: on `escalate`, the question for the orch, options listed, the recommended one first.

It escalates when it doubts a note's grouping or whether a darn run can build it, when a note needs a Discussion, a project or the view across runs beyond `depends_on`, or when a write it needs is refused.
Tasks it already made stay as they are on an escalate; the report names them.

Rationale: the triage rules are the orch's today and stay one set; the agent applies them to one line, and what needs the orch's view goes back to it.

### D5 — The board guard of the triage strand

At the start the dobby writes the triage record: the agent's full strand name and its listing's slugs, a file in the dobby's geometry, removed at the conclusion.
A board opened by a session of the `triage` role reads that record, as the intake strand's board reads the intake record.
The guard judges the net change from the loaded board under the write lock, and the triage strand may make only two kinds of write:

- A create write turns exactly one note of its listing, loaded as a note, not parked and without `outsider_text`, into a task, in a `merge` or an `upsert`.
  The task has recipe `darn` and profile `light` or `solid`; its `depends_on`, body, labels and status may change, and its project may stay or take the project of a note the write removes.
  The write may remove other notes of the listing, loaded as notes, as the merge folds them in.
  It may release the task it creates, by a null status, only when that task is in no project or in a done project.
- A skip write sets `triage_skip` on a note of its listing whose loaded `triage_skip` is empty, and changes nothing else.

Every other change is refused with a way forward naming the two writes:
an entry outside the listing, a remove with no task created in the same write, a release of a task the write did not create, a project release, a project cleared or set to one no removed note had, another recipe or profile, `run_settings`, `account`, `priority`, `front`, `lane`, `order`, and a rename.
A strand the record does not name writes nothing, with the way forward to end the strand.
`checkTaskCreation` lets the strand the record names create tasks; every other run agent stays refused.

Bound: the guard lets through only darn tasks made from notes the dobby listed, each released only in the write that made it and only outside a live project.
A note the orch took first is gone or a task when the agent's write lands, so that write is refused, never doubled, and a draft the orch made is never released by the agent.

Rationale: the entry asks for a board guard that keeps the agent to its batch's notes, and the intake guard already judges a cold strand's net change against its record.

### D6 — Conclusion, hand-on and the event record

The triage agent's conclusion runs in a dobby step of its own each tick, as `piecerStep` does, not inside the triage step that an adopt hold skips.
The dobby concludes the agent on the tick its report reads, or at its deadline, then stops its strand and removes its triage record.

- `settled`: the dobby records one `lym-settle` event, actor the triage agent, whose text names each task made with its notes, each note skipped and each note waiting.
  It reaches the orch as a piecer's settle does: in the `[dobby report]` mail while `beam.orch_wake_batched` lists `lym-settle`, and otherwise at once as a line opening `[dobby triage-agent]`.
- `escalate`, an unreadable report, or the deadline: the dobby owes the orch the line it took, re-rendered over the listed notes `covered()` still selects.
  The line ends with the tasks the strand made and the notes it removed, read from the board against the listing, and with the agent's question or reason.
  It is posted on each tick until it posts, a failure logged once per episode, as today's lines are while the orch is not live.

The triage agent's board writes are recorded as board-write events with its strand as actor and their why, as every strand's are.
`internal/hubevents` counts the `triage` role among its deciding callers, so those writes and the settle land in `digest.md`.

Bound: no line at `full` is dropped; each ends as a settle the orch reads or a line the orch takes.

Rationale: the operator's decision that one-shot agents write their why to the event record and the orch reads a digest and may override.

### D7 — The orch's texts

- `contracts/orchrole/role-autonomy.md`, Who takes each call at full: the triage row's seat becomes the triage agent, a cold agent the dobby starts per line, model key `beam.triage_agent`.
  A paragraph after the piecer's says what the triage agent takes, what it hands on, and how its settle reaches the orch as `[dobby triage-agent]` or in the `[dobby report]` mail.
- `contracts/orchrole/role-triage.md`: at `full` a `[dobby triage]` line reaches the orch only as a triage agent's hand-on, with its question or reason, and the orch settles it by the same full-stamped rules.
  The orch reads the triage agent's calls in the digest and overrides one it disagrees with: clears a `triage_skip`, after which the note comes back on the next line that goes or in the Releasing notes sweep once past `beam.triage_wait_h`, or changes, holds or folds back a task the agent made.
- `docs/overview.md`: the triage agent beside the piecer, with its keys, rows, guard and hand-on.

Rationale: the seating table already says "you, until a triage agent takes it"; this task is that agent.

### D8 — Glossary line

`internal/heddleengine/glossary.md` gains:

- **triage agent**: the cold agent the dobby starts under full autonomy for a `[dobby triage]` line, which bundles the line's notes into darn tasks and releases them, or marks a note `triage_skip`, and hands the rest to the orch. Never: triage fork, triage bot.

Rationale: the term is new and names a role the orch and the operator talk about.

## Constraints

- `PATTERN-autonomy-table`: every branch on who takes triage asks `stopclass`; no Go code tests the level itself.
- `PATTERN-engine-parity`: the `triage` role gets on every engine what it gets on another, and the shuttle parity test covers it, as the piecer's landing added.
- `PATTERN-refusal-way-forward`: each guard refusal names its way forward, tested by one broad guard test.
- `PATTERN-hub-events`: a failed event write never fails the triage step or the conclusion.
- `PATTERN-lym-files`: the triage record and the report live under `.lym`, named through the dobby's geometry.
- `PATTERN-file-length`: `internal/dobbyengine/piecer.go` and `internal/dobbyengine/triage.go` stay under the cap; the triage agent's code goes in its own file.
- The existing promote guard on a discussed note, `checkDiscussedPromotion`, still applies to the triage strand.

## Auto-mode assumptions

- The agent sets `depends_on` itself by the mechanical module-label rule, in the write that makes the task, so a released task waits on the tasks it overlaps.
- Placing a no-project task in the hub's bundled-fixes project is left to the orch, since that project is named only in heddle rules the guard cannot read.
- No context cap on the agent's launch: the 100k cap was set for Haiku workers.

## Open risks

- For the parent: the entry's operator decisions say the orch keeps "overlap and `depends_on`", and its Idea says the agent "bundles and releases darn tasks".
  D4 has the agent set `depends_on` by the module-label rule and release in the same write, the orch overriding through the digest.
  The other reading leaves draft every task whose `depends_on` would name a running or released task, for the orch to set and release.
  Recommended: keep D4, since the rule is mechanical and the release waits on the tasks it names.

## Acceptance criteria

- tier0, `internal/dobbyengine`, one broad test over the triage step and the conclusion step with stand-in seams (D1, D2, D6):
  a line at `full` starts one agent, records a `triage` event and posts nothing to the orch;
  a second line while it is in flight does not go, and `LineOwed` stays set;
  a `settled` report records a `lym-settle` event whose actor is the triage agent, marks the notes seen and removes the triage record;
  an `escalate`, an unreadable report and the deadline each owe the orch the line, ending with the tasks made and the reason, leaving out a note now skipped;
  a hand-on post that fails is retried on the next tick and the notes stay unseen until it posts;
  a failed start posts the line as today;
  a line at `halts` goes to the orch unchanged;
  a restarted dobby concludes an in-flight agent from its state.
- tier0, `internal/boardengine`, one broad table test of the triage strand's guard (D5):
  a merge that edits the kept listed note into a released darn task, a single-note upsert to a draft darn task in a live project, and a `triage_skip` on a listed note pass;
  refused with a way forward: an unlisted note, a bare remove, a release of a task the write did not create, a project release, a cleared project, recipe `motif`, profile `wide`, a promote of an `outsider_text` or parked note, a skip over a set reason, and a strand the record does not name;
  `checkTaskCreation` passes the named strand and still refuses a run agent.
- tier0, `internal/stopclass`: the three rows read `none`, `none`, `lym` and render in the table (D3).
- tier0, `internal/hubevents`: an event whose actor is a `triage` strand is important (D6).
- tier0, the dobby's config test: `beam.triage_agent` defaults to `sonnet` and `beam.triage_agent_timeout_min` to 20 with floor 1 (D2).
- Review: `contracts/stencils/beam/beam-template-triage-agent.md` (new) states D4's steps, the one-write create and release, the never-list, the escalation cases and the report keys (D4).
- Review: `contracts/orchrole/role-autonomy.md` seats triage on the triage agent with `beam.triage_agent` and names `[dobby triage-agent]`, and `contracts/orchrole/role-triage.md` says a line at `full` arrives only as a hand-on and how the orch overrides (D7).
- Review: `docs/overview.md` describes the triage agent's keys, rows, guard and hand-on (D7).
- Review: `internal/heddleengine/glossary.md` holds D8's line (D8).
