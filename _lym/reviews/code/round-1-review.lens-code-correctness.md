```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes against concrete inputs.

**Function/branch list**

- `outsideRunStepsWarning`, kind gate. Inputs: a note, a project, a task. Note and project return ""; a task goes on. Correct.
- `outsideRunStepsWarning`, done gate. Input: a task whose status is done. `isDone` returns "". Correct.
- `outsideRunStepsWarning`, hardener gate.
  - A task with `Recipe: "hardener"` returns "". Correct.
  - A task with `Recipe: ""` on a board whose `board.default_recipe` is hardener is not exempt, though its run is a hardener run. Wrong (F3).
- `outsideRunStepsWarning`, empty body. `Split("", -1)` gives `[""]`, no step matches, and the result is "". Correct.
- `outsideRunStepsWarning`, matching.
  - The trial body asking every step names all three, in table order. Correct.
  - Step words split across a blank line give nothing. Correct.
  - "File one task on the ts hub and start its run" gives nothing. Wrong (F1).
  - "Configure the hub's gate.yaml" gives nothing. Wrong (F1).
  - "Run lym config set gate.scoper typescript on the hub" gives nothing. Wrong (F1).
  - "Set up a hub called ts from the repo lym-typescript" gives nothing. Wrong (F1).
- `outsideRunStepsWarning`, format. Several steps found are joined with ", " and the slug is quoted with `%q`. Correct.
- `UpsertTaskReporting`, `!existed` branch. A new task with a step body warns. Correct.
- `UpsertTaskReporting`, kind change.
  - Note to task warns. Correct.
  - Task to note returns "" through the kind gate. Correct.
- `UpsertTaskReporting`, body change. A body edit that adds a step warns. Correct.
- `UpsertTaskReporting`, title-only edit. Silent. Correct.
- `UpsertTaskReporting`, recipe change from hardener to darn on a task whose body asks a step: silent, though the task is newly exposed. Wrong (F2).
- `UpsertTaskReporting`, done task reopened (status set back to open), body asking a step: silent, though the task is newly exposed. Wrong (F2).
- `UpsertTaskReporting`, `store.UpsertTask` error. Returns nil, err, and the warning stays unset. Correct.
- `UpsertTaskReporting`, refusal after `fn`, such as a run agent creating a task. The critical section returns err, and the caller returns `UpsertResult{}`, so no warning leaks. Correct.
- `UpsertTaskReporting`, closure re-run. `fn` runs once (`board.go`, `boardCriticalSectionRollingBack` line 160), so no stale warning carries over. Correct.
- `PromoteTo`, `!changed`. Returns `noWrite` with no warning. Correct.
- `PromoteTo`, promote that sets `--recipe hardener`. The returned task carries the recipe and is exempt. Correct.
- `PromoteTo`, error path. The warning is dropped with the error. Correct.
- CLI promote, warning join. Both warnings empty: no key. One warning: that text. Both: joined with "\n". Correct.
- CLI upsert, `--record-file` branch (`cli.go:786-787`). `UpsertTaskWithRecord` runs `store.UpsertTask(fields)` on an existing entry, so it can change a task's body or kind. `StepsWarning` is never filled on that path. This is a gap against the help text and lies on the scope boundary (the summary declares it), so I note it here and raise no finding.

**Findings**

F1
- severity: MEDIUM
- class: design
- location: `internal/boardengine/outsidesteps.go:98-121`
- summary: The config and other-hub patterns only fire when "hub" is preceded by one of seven qualifiers (another, other, new, sandbox, trial, second, fresh), or when the text says "hub-wide". So bodies that name the hub by shortname or say "the hub" are missed: "File one task on the ts hub and start its run", "Configure the hub's gate.yaml", "Run lym config set … on the hub". So is "Set up a hub called ts", which uses no form of "clone". These are the wordings the decision record asks to catch.
- evidence: the handler's regex probe in the shared context; the patterns at `outsidesteps.go:98` and `:110-121`.

F2
- severity: LOW
- class: design
- location: `internal/boardengine/siblings.go:170`
- summary: The trigger looks only at body and kind changes. It stays silent when an upsert newly exposes an unchanged step body, either by changing a task's recipe away from hardener or by reopening a done task. Both of those leave a task whose run will hit the refused step.
- fix: warn when `outsideRunStepsWarning(task)` is non-empty and `outsideRunStepsWarning(before)` was empty, or the body changed.
- evidence: `siblings.go:170`; `outsidesteps.go:131`.

F3
- severity: LOW
- class: design
- location: `internal/boardengine/outsidesteps.go:131`
- summary: The hardener exemption reads `task.Recipe` alone. A task with an empty recipe on a board whose `board.default_recipe` is hardener runs as a hardener but still gets the warning. `Board.RecipeOf` resolves the effective recipe.
- evidence: `board.go:79-82` (`RecipeOf`: own recipe, else `board.default_recipe`); `outsidesteps.go:131`.

I created no throwaway repositories.

Tool calls:
1. `internal/boardengine/board.go` lines 75-100, the call pattern of `boardCriticalSectionRollingBack`, and `internal/boardengine/recordupsert.go` lines 14-70. My context lacked `RecipeOf`'s body, whether the critical section re-runs `fn`, and what the `--record-file` path writes.
