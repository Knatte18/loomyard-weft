```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case.

**Decisions walked**

- D1, two fresh notes A and B at `full`, agent in flight, then settled: purpose met. While the agent is in flight the line is held and `LineOwed` is kept. At the settle, A and B enter Seen.
- D2, `beam.triage_agent` unset, so `sonnet`, and a 20-minute deadline: purpose met.
- D3, a line at `full` with the three new rows: purpose met. The `darn-from-triage` row keeps `triageLine`'s ask for the hand-on.
- D4/D5, case 1: a single listed note A with no project, upserted to a darn task with `"status": null`. Purpose met only by accident, because the board cannot see the null (see W1).
- D4/D5, case 2: note A in live project P, which D4 says the agent leaves draft, so it sends no status. **Broken (W1).**
- D4/D5, case 3: note A in no project, and a module-labelled running task exists, so the arbiter's test says leave it draft. **Broken (W1).**
- D4/D5, case 4: merge keeping A (high priority, no project) and removing B (issues [5], in live project Q's order). `firstRemovedProject` moves the task into Q; the status is untouched, so it is nil. **Broken (W1):** the write is refused as a live-project release.
- D4/D5, case 5: merge keeping A (priority set to `normal`, done project) and removing B (in project Q's order). The fields the merge changes on its own pass:
  - `issues` (`carriedIssues`);
  - `priority`, cleared by `normalizeTask`;
  - Q's `order`, rewritten by `mergeOrders`;
  - `released`, stamped by `stampReleases`, because the loaded kind was not task.

  Purpose met.
- D5, outsider case: removed note B carries `outsider_text`, so `MergeTasks` marks the kept task at `store.go:1296-1300`. The write is refused. Purpose met.
- D6 settled case: the dobby's own worktree is at `halts`, and the notes sit in a beam project whose chain resolves `full`. **Broken (W2).**
- D6 escalate case: agent skips note C, the hand-on posts, then the orch clears the skip. `advanceTriage` finds C in Seen and skips it (`triage.go:184`), so C is not held. `postTriage` lists C, not fresh, on the next line that goes. Purpose met.
- D6 escalate case, variant: the skip is cleared while the agent is still in flight. **Broken (W3).**
- D7, D8: text-only changes, nothing to run. Purpose met.

**Findings**

W1. BLOCKING, design, `_lym/discussion/decision-record.md:131`
- Summary: D5's release path cannot tell "release by a null status" from "leave draft", because a note loaded as a note already has a nil status. So "the board passes that task's slug to `applyDraftRule` as released" can only mean every task the triage strand creates with an empty status.
- What happens:
  - Every task the agent means to leave draft by sending no status is released when it has no project or a done project. This breaks the arbiter entry's depends_on test (case 3).
  - It is refused as a release when it sits in a live project. This breaks D4's "leave a task in any other project draft" and the acceptance row "a single-note upsert to a draft darn task in a live project … pass" (case 2). It also breaks a merge whose `firstRemovedProject` carries a live project onto the task (case 4).
- Evidence:
  - `internal/boardengine/draft_test.go:62-68`: the note is seeded with no status, and the upsert is `"status": nil`.
  - `internal/boardengine/draft.go:34-45`: the rule reads only the after status and the loaded kind.
  - `internal/boardengine/board.go:159-177`: the critical section sees the mutation's result type, never the payload's status key.
  - `internal/boardengine/store.go:1258-1262`: a merge carries the removed note's project onto the task.
- Fix: state the signal the board judges by. Either the agent writes `"status":"draft"` explicitly to leave a task draft, and D4, the stencil and the acceptance rows say so, or the mutation reports that the payload named a null status. The release decision must rest on that signal, not on an empty status.

W2. MEDIUM, design, `_lym/discussion/decision-record.md:154` (reopens F4)
- Summary: D6 judges the settle's delivery at "the line's level, which the dobby read with `Triage.Level` at the start". But `Triage.Level` reads the dobby's own worktree level, while a line's level is its notes' chain level.
- Effect: `postTriage` groups lines by `note.Level`. A `full` line from notes under a dobby whose own level is `halts` judges `stopclass.Decide(stopclass.ActionOrchWake, halts, …)`, so the settle wakes the orch even when `beam.orch_wake_batched` lists `lym-settle`.
- Evidence:
  - `internal/dobbyengine/triage.go:36-37`: `Level` reads "the beam.autonomy the dobby's own worktree resolves to".
  - `internal/dobbyengine/triage.go:315-329`: lines are grouped per `note.Level`.
- Fix: keep the `level` of the line `postTriage` would have posted, which is `full` by D1's start condition, in the in-flight state, and drop the `Triage.Level` attribution. This route came from F4's own fix text, so it may be better carried as F4 `open` than raised new.

W3. LOW, design, `_lym/discussion/decision-record.md:159`
- Summary: D6's claim that "a skip the orch clears later finds the note seen and not held" fails when the skip is cleared while the agent is still in flight, before the settle or the hand-on.
- Mechanism: the note is then covered and outside Seen, and the last tick read it uncovered. `advanceTriage` puts it in Held, which is never cleared while the note exists, and `postTriage` never lists a held note. The note waits for the orch's sweep past `beam.triage_wait_h`.
- Evidence:
  - `internal/dobbyengine/triage.go:184-191`: covered, not in Seen, and the last tick read it uncovered, so it goes into Held.
  - `internal/dobbyengine/triage.go:302`: `postTriage` skips held notes.
- Below the incremental round's BLOCKING bar; reported for the handler's judgement.

Tool calls: none. I created no throwaway repository.
