## Goal

The board guard of the triage strand, its record reader and the triage role name

Takes: D5 whole, bar its clause that the dobby writes the triage record at the start and removes it at the conclusion, which the second part builds; and D2's clause that seats the role `triage` in `agentname`, the constant only, since `agentconfig` is the second part's. The guard follows the intake guard's shape: `checkIntakeStrand` in `internal/boardengine/intakeguard.go`, judged in the `Board` write path after `applyDraftRule` and `stampReleases`, with the listing handed in through `boardengine.Config` as `IntakeListing` is, and `internal/boardcli/cli.go` matching the strand's role and loading the record as it does for intake. `checkDiscussedPromotion` still applies to the triage strand. `store.go` is past the file-length cap and may only shrink, so the guard goes in its own file.
Delivers: A board opened by a session of the `triage` role reads the triage record and lets that strand make only D5's create write and skip write, each judged on the net change under the write lock; every other change, and every write by a strand the record does not name, is refused with a way forward naming the two writes; `checkTaskCreation` passes the strand the record names and still refuses every run agent.
Exports: `agentname.RoleTriage` (`triage`); `lymdirs.TriageRecordName` and `hubgeom.TriageRecordPath`, the record's file in the dobby's geometry under `.lym`; `boardengine.TriageRecord`, JSON keys `strand` (the agent's full strand name) and `listing` (its listing's slugs), with `boardengine.ReadTriageRecord(path)`, which the second part's writer marshals the same type for.

## Scope

The part changes these packages:

- internal/boardengine (about 600 changed lines)
- internal/boardcli (about 90 changed lines)
- internal/agentname (about 6 changed lines)
- internal/hubgeom (about 12 changed lines)
- internal/lymdirs (about 4 changed lines)

## Decisions

### D5 — The board guard of the triage strand

At the start the dobby writes the triage record: the agent's full strand name and its listing's slugs, a file in the dobby's geometry, removed at the conclusion.
A board opened by a session of the `triage` role reads that record, as the intake strand's board reads the intake record.
The guard judges the net change from the loaded board under the write lock, and the triage strand may make only two kinds of write:

- A create write turns exactly one note of its listing, loaded as a note, not parked and without `outsider_text`, into a task, in a `merge` or an `upsert`.
  The task has recipe `darn` and profile `light` or `solid`; its body and labels may change, and its project may stay or take the project of a note the write removes.
  The write may remove other notes of the listing, each loaded as a note without `outsider_text`, as the merge folds them in.
  A write whose created task carries `outsider_text` is refused, with the way forward to leave the marked note out of the bundle and report it `waits`.
  A write that names a listed note no longer loaded as a note is refused, with the way forward to report that note `gone`.
  The changes a merge and a kind change make by themselves pass too:
  the task's `issues` grown by the removed notes' issues (`Store.carriedIssues`, `internal/boardengine/merge.go`);
  its `priority` cleared, since a task carries none (the task-priority refusal in `internal/boardengine/task.go`);
  and the `order` of a project that named a removed listed slug, rewritten to name the kept slug in its place (`Store.mergeOrders`, `internal/boardengine/merge.go`).
  The guard's field diff does not compare `created`, which a merge may move, since `replayFields` holds no such field.
  The created task's status after the write must be `draft`.
  The guard judges the board after `applyDraftRule` and `stampReleases` have run, as the intake guard does (`checkIntakeStrand` in the `Board` write path, `internal/boardengine/board.go`),
  and the rule drafts a note made a task whose status the write leaves empty, since the triage strand's write passes no slug as released.
  So a write that names no status, null or `""` passes, and the task reads draft.
  A write that leaves the task another status, one `ApplyPatch` stores as the write names it, is refused, with the way forward to leave the status unset.
- A skip write sets `triage_skip` on a note of its listing whose loaded `triage_skip` is empty, and changes nothing else.

Every other change is refused with a way forward naming the two writes:
an entry outside the listing, bar the project `order` a merge rewrites, a remove with no task created in the same write, a removed note carrying `outsider_text`, a release of any task, a project release, a project cleared or set to one no removed note had, a `depends_on` set, another recipe or profile, `run_settings`, `account`, a `priority` set rather than cleared, `front`, `lane`, an `order` change beyond the merge's own rewrite, and a rename.
A strand the record does not name writes nothing, with the way forward to end the strand.
`checkTaskCreation` lets the strand the record names create tasks; every other run agent stays refused.

Bound: the guard lets through only darn tasks made from notes the dobby listed, each draft and with no `depends_on`.
No task the triage strand creates carries `outsider_text`.
A note the orch took first is gone or a task when the agent's write lands, so that write is refused, never doubled.

Rationale: the entry asks for a board guard that keeps the agent to its batch's notes, and the intake guard already judges a cold strand's net change against its record.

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
  `TestDraftStatus` in `internal/boardengine/draft_test.go` pins it with the row "a note upserted to a task with a null status reads draft".

## Auto-mode assumptions

- Placing a no-project task in the hub's bundled-fixes project is left to the orch, since that project is named only in heddle rules the guard cannot read.
- No context cap on the agent's launch: the 100k cap was set for Haiku workers.
  Commit `a90c39829` ("Cap the piecer session's context at its launch") states that "Haiku workers are to stay under 100k tokens of context",
  and `piecerContextCap` in `internal/dobbyengine/piecer.go` is the cap it set.

## Open risks

## Acceptance criteria

- tier0, `internal/boardengine`, one broad table test of the triage strand's guard (D5):
  a merge that edits the kept listed note in no project into a darn task passes and reads draft;
  a merge that keeps a prioritised listed note and removes a listed note that holds issues and is named in a project's order passes;
  a single-note upsert to a darn task in a live project passes and reads draft, and a `triage_skip` on a listed note passes;
  refused with a way forward: an unlisted note, a bare remove, a create write that leaves its task a status other than `draft`, a create write that sets `depends_on`, a merge that removes a listed note carrying `outsider_text`, a release of a task the write did not create, a project release, a cleared project, recipe `motif`, profile `wide`, a promote of an `outsider_text` or parked note, a skip over a set reason, and a strand the record does not name;
  `checkTaskCreation` passes the named strand and still refuses a run agent.
