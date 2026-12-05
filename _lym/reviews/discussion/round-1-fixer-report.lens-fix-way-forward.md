```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: check that every refusal, next step, row or test the fix introduced can be reached and leads to progress.

**[MEDIUM] Two new ways forward clash with D4's rule that a refused write escalates**
- Changed text, D1 Bound: "D5 refuses the later one … when the orch wrote first, the agent reports that note `gone`."
- Changed text, D5: "A write whose created task carries `outsider_text` is refused, with the way forward to leave the bundle a note."
- Problem: D4 still says the agent "escalates when … a write it needs is refused".
  So an agent that follows D4 hands the line to the orch instead of reporting `gone` or leaving the bundle a note.
  D5 also says every other refusal names "the two writes" as its way forward, and that tells the agent neither to report `gone` nor to drop the note and rebuild the bundle.
- Effect: the orch is woken for a race the record calls harmless, and the two outcomes the fix promises cannot be reached by D4's rules.
- Evidence: the D4 text "or when a write it needs is refused", D1's new Bound sentence, and D5's "Every other change is refused with a way forward naming the two writes".

**[LOW] The priority allowance relies on a step D4 never gives the agent**
- Changed text, D5: "its `priority` cleared, since a task carries none".
- Changed text, the acceptance row "a merge of a prioritised listed note … passes".
- Problem: D4's create-write upsert lists kind, recipe, profile, `depends_on`, body, labels and project. It does not list clearing `priority` with `normal`.
  The board's refusal (`internal/boardengine/task.go:382-384`) offers two ways out. One is "set normal". The other is "make a note a task with lym board promote", and D5's guard refuses a promote because it allows only `merge` or `upsert`.
- Effect: the agent can still reach the passing write, but only after a refusal, and that refusal is one of the cases where D4 says to escalate.

**[LOW] The acceptance row may not exercise the order allowance**
- Changed text: "a merge of a prioritised listed note … is named in a project's order passes".
- Problem: `Store.mergeOrders` rewrites only removed slugs, and it leaves out the kept slug (`internal/boardengine/merge.go`: `removed := slices.DeleteFunc(... slug == into)`).
- Effect: if the row's note is the kept note, no order changes, and the row passes without testing the allowance. The row should say the note named in the order is a removed listed note.

Tool calls:
- One grep, of `recordRunEvent` in `internal/dobbyengine/events.go` and of `triage_skip` in `internal/boardcli`. I needed to check two things my context did not show:
  - a settle event with no slug still gets the worktree as its beam, which it does, so the flush-scope claim can be met;
  - `lym board list` shows `triage_skip`, which it does, so the orch's sweep can see a skip.

I created no throwaway repositories.
