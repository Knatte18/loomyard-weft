```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points.

**Decisions** (board entry `## Goal` → `## Idea`; the record has no `Added after Discussion` entries)
- **G1:** amend D10's sentence "so that launch's first status line call finds and removes the reservation", and the matching tier1 criterion, to say the first status line call that carries the launch's activity.
- **G2:** add a reader that resolves a recipe's first row's kind and model before launch, and have dobby's reservation carry them. The entry offers amending D10 to make a reservation without them the design as the alternative.

**Per change**
- **C1:** `internal/loomrecipe/firstsession.go` `FirstSessionOf`/`rowGateHolds`, plus the `internal/loomrecipe/doc.go` paragraph → G2 (the reader).
- **C2:** `internal/shedrecipe/sessionrows.go` `SessionModelKey`/`StartsWithoutSession`, plus the `internal/shedrecipe/doc.go` section → G2 (the per-engine knowledge the reader walks with).
- **C3:** `internal/shedrecipe/registry.go` engine-name constants → forced by C2. C2's tables name the same engine strings, and PATTERN-code-conventions wants such a name as one named constant.
- **C4:** `darnengine.WriterModel`, `driftengine.ExpectModel`/`expectModelKey`, `loomengine.{Discussion,Plan,Parts,Raddle}Model` → forced by C2, which needs each writer row's model setting.
- **C5:** the `loomengine` parts, plan and raddle tables and the `driftengine` `ConfigSpec`/`LoadConfig` switched to the C4 names → forced by C4. One key spelled in one place, under PATTERN-code-conventions.
- **C6:** `internal/battencli/accountpick.go` `firstSessionKindAndModel` and the `AdmitTaskStart` call → G2 (dobby's reservation carries the kind and model).
- **C7:** `docs/reference/claude-accounts.md` Admission paragraph → forced by C6, since the old text said dobby reserves with no kind or model.
- **C8:** `TestFirstSessionOf` and `TestAdmitTaskStart_ReservesTheFirstSessionsKindAndModel` → G2 (tests of C1 and C6).
- **C9:** seam allowlist additions in `internal/loomrecipe/seam_enforcement_test.go` and `internal/shedrecipe/seam_enforcement_test.go` → forced by the imports C1 and C2 add. Each commit carries a `Loosened-Check:` trailer.

**Per decision**
- **G1** → no change in the diff. The repository text already says what G1 asks: `docs/reference/claude-accounts.md:138` reads "A reservation is dropped by its launch's first status line call that carries activity", and the `recordLaunch` doc in `internal/shuttleengine/claudeengine/sessionledger.go:287` says the same. D10 and its tier1 criterion live in another task's decision record, not in this repository, so no change to this diff can build G1. I raise no scope finding: the summary states this ("so no repository file changes for it"), and nothing in the repository contradicts the amended wording.
- **G2** → C1, C2, C6, with C3, C4, C5, C7, C8 and C9 forced by them.

**Findings**

1. **MEDIUM, scope.** `internal/battencli/accountpick.go:91-94` (`AdmitTaskStart` → `firstSessionKindAndModel` error return).
   - The diff makes a change G2 does not license: a failure of the new reader now refuses the task start.
   - Such failures include an unopenable board, an entry missing from the board, a recipe name with no embedded recipe, a non-bool entry-gate setting, and a model-spec that fails to parse or resolve, or a registry that fails to load.
   - G2 asks only that the reservation carry the kind and model. Before this diff those starts were admitted, with the run itself halting at its row with a way forward.
   - Evidence: the diff's `accountpick.go` hunk returns `StartAdmission{}` with an error, and `internal/dobbyengine/starts.go` `admitStart` turns any error into `refusedStart` with a backoff, so the task is held.
   - Fix: on a reader error, reserve with an empty kind and model (logging the error), as the code already does when the walk is unsure. Then `firstSessionKindAndModel`'s failures never change whether a task starts.
   - This may duplicate the code-correctness lens's finding on the same lines; the handler dedups.

Outside this lens, noted only: the reader ignores the board entry's `run_settings` and `profile`, which `internal/boardengine/task.go:53-57` holds. G2 resolution can therefore differ from the run's. That belongs to the correctness lens and the handler.

Tool calls: none made; the inherited context held everything this lens needed.
