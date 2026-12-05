```yaml
lens: interactions
outcome: reported
```

Task: interactions lens, covering pairs of the record's decisions that act on the same state, checked for contradictions.

**Pairs checked**
- D4 × D5 (the create write's `depends_on`): held between the two, but both are broken against the added entries (see F-A).
- D4 and D5 "release by null status" × the released slug D5 has the board pass to `applyDraftRule`: broken (F-B).
- Added entry (parent, path c) × added entry (arbiter, path a): broken (F-C).
- D3 `triage-agent-darn` row × the arbiter entry: broken (part of F-A).
- Constraints bullet "the one-write create and release of D4 needs the released slug" × the parent's path-(c) entry: broken (part of F-C).
- Auto-mode `depends_on` assumption and the Open risks entry × both added entries: broken (part of F-A).
- boardengine acceptance pass row "null status ... leaves the task released" × the parent entry: broken (F-C). Its refused list × the arbiter entry: broken, because it lacks "a create write that sets depends_on" (F-A).
- boardengine acceptance pass row "single-note upsert to a draft darn task in a live project" × D5's released-slug pass: broken (F-B).
- D6 settle level × D1 start level: broken (F-D).
- D1 seen set at conclusion × D6 escalate seen set × D7 "a cleared skip comes back on the next line": held after the hand-on posts. Broken for a skip cleared while the agent is still in flight (F-E).
- D4 read step × D5 create-write allow-list (`triage_skip`): broken in a narrow case (F-F).
- D1 one agent per dobby × D7 and the orch's sweep: held, because D1's Bound names the write lock and D5's "loaded as a note" check.
- D2 deadline × D6 conclusion at the deadline: held.
- D5 removes the triage record at the conclusion × D6 posting the hand-on each tick: held, since the strand is stopped first.
- D6 hand-on re-rendered over `covered()` × D5 tasks made from notes: held.
- D3 rows read through `stopclass` × the `PATTERN-autonomy-table` constraint and D6's direct `stopclass.Decide`: held.

**Findings**

F-A — BLOCKING, consistency, `_lym/discussion/decision-record.md:87-90`
- Summary: D4, D5, D3, the Goal, the Auto-mode assumption, Open risks and the boardengine acceptance row were not aligned with the arbiter's added entry.
- D4:88 still sets `depends_on` in the upsert, and D4:90 still has the agent set it by the module-label rule.
- D5:121 lets `depends_on` change, and D5:137 does not list a `depends_on` set among the refused changes.
- D3:72 and the Goal (line 7) release every task in no project or a done project, with no "waits on nothing" test.
- Auto-mode line 226 says the agent sets `depends_on`.
- Open risks lines 234-237 still put a question that the added entries settle. By the rubric that is a consistency finding, and the fix drops the line.
- The acceptance refused list (256) lacks "a create write that sets depends_on".
- Evidence: `decision-record.md:205`, the arbiter entry, lists each of these alignments.

F-B — BLOCKING, design, `_lym/discussion/decision-record.md:131-133`
- Summary: the board cannot tell "release by a null status" from "left untouched" for a note made a task. So D5's released-slug pass either releases every task the agent creates, or refuses every create in a live project.
- A note's loaded status is nil. The `draft_test.go:62-66` row seeds a plain note and upserts it with `"status": nil`, and the result is identical to an upsert that omits status.
- `applyDraftRule` (`draft.go:34`) and `stampReleases`/`releases` (`queue.go:98-99`) see only the after-status, and the board's write path (`board.go:159-177`) builds `released` from the result type, not from the payload.
- Consequences under D5's rule ("passes that task's slug as released ... the guard then refuses the write if the task sits in a live project"):
  - D4:92 "leave a task in any other project draft" and the acceptance pass row at 255 ("single-note upsert to a draft darn task in a live project ... pass") are refused unless the agent writes `status: "draft"` explicitly. No decision states that.
  - The arbiter's rule to release only a task whose `depends_on` rule names nothing cannot be honoured by omission. A no-project task the agent meant to leave draft is released.
- Fix: D4 and D5 state that a task left draft is written with status `draft` explicitly, and that the board passes as released only a created task whose after-status is nil. Alternatively, D5 names how the board reads the payload's null status, and the acceptance rows are aligned with it.

F-C — MEDIUM, decision, `_lym/discussion/decision-record.md:191-207`
- Summary: the two added entries settle F1 and F6 in opposite ways, and the record does not say which one stands.
- The parent's entry (193) takes path (c): every task stays draft, D5 has "no release to refuse", and the Goal, D3 and D4 drop the release.
- The arbiter's later entry (205) keeps path (a): a one-write release of tasks that wait on nothing.
- The Constraints bullet at 218-222 and the acceptance pass row at 253 follow (a), against the parent's entry.
- Fix: for the parent, confirm that the arbiter's entry supersedes path (c), or withdraw one entry with `lym loom decision replace`.

F-D — MEDIUM, consistency, `_lym/discussion/decision-record.md:154`
- Summary: D6 judges the settle's delivery at "the line's level, which the dobby read with `Triage.Level`". `Triage.Level` reads the dobby's own worktree level, not the line's level.
- Lines go per note level (`triage.go:315-329`, `note.Level`), and D1 starts the agent only for a line at `full`.
- When the dobby's own level differs from the notes' resolved level, the settle is judged at the wrong level, and its batching can diverge from the line it concludes.
- Evidence: `triage.go:36-37` "Level reads the beam.autonomy the dobby's own worktree resolves to", and `triage.go:315-330`.
- Fix: keep in the in-flight state the level of the line the agent took, from `postTriage`'s loop, and drop the `Triage.Level` source.

F-E — LOW, design, `_lym/discussion/decision-record.md:159`
- Summary: a skip that the orch or operator clears while the agent is still in flight leaves the note permanently held, against D7:178.
- The tick after the skip reads the note uncovered (Read, not Covered). Once the skip clears, the note is covered and not yet in the seen set, because D1:42 adds notes only at the conclusion. So `advanceTriage` puts it in the held set (`triage.go:184-190`).
- The held set is cleared only when the note is gone (`triage.go:168`), and `postTriage` skips held notes (`triage.go:302`).
- Fix: D6 removes the line's listed notes from the held set when they enter the seen set, or D1 adds them to the seen set at the start, with the hand-on retry unchanged.

F-F — LOW, design, `_lym/discussion/decision-record.md:85,120-121`
- Summary: a kept note that gains a `triage_skip` after the listing makes the create write fail with D5's generic refusal.
- `normalizeTask` clears `triage_skip` on a non-note (`task.go:368-371`), `replayFields` compares `triage_skip` (`replay.go`), and D5's allow-list does not admit it.
- D4's read step does not skip a note whose `triage_skip` is set, so the agent attempts the write and gets a refusal with no specific way forward.
- Fix: D4 skips a listed note that now carries `triage_skip`, reported `waits`, and D5 refuses the case with that way forward.

Tool calls: none.
Throwaway repositories: none created.
