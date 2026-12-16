```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record, and each goal point to the changes that build it.

**Decisions.** The record is the only answer key, with no plan and no `Added after Discussion` entries. Its goal points under `## Goal` are:
- **G1:** the committed form, `PATTERN.md` and `pattern/`, stays as today.
- **G2:** `PATTERN.local.md` is rendered by heddle from the hub's entries and added to git's `info/exclude`, so it never travels.
- **G3:** when both forms exist, lym reads both.
- **G4:** `internal/pattern` owns the lookup order: anchor first, worktree root as fallback. This is already built.
- **Q1:** how the local form holds what `pattern/` holds.
- **Q2:** how heddle stores entries with the structure that webster, the plan checks, patternlint and the bouncer read.
- **Q3:** moving an existing repository's committed entries into heddle by script, loomyard's own `pattern/` included.
- **Q4:** which form wins when both define an entry.
- **Q5:** how a run adds an entry to the local form while keeping the rule's coupling to its code, for example by the landing writing it.

**Per change:**
- **C1** (`internal/pattern/local.go`, `doc.go`, `pattern.go` `ReadRules`/`Directive`, `local_test.go`) builds G3, Q1 and Q4, and uses G4's lookup order.
- **C2** (heddleengine `pattern-file` target: `patterntarget.go`, `target.go`, `render.go`, `store.go` validation, `targetviews.go`, `overview.go` summary, `doc.go`, `placement-rules.md`, tests) builds G2 and Q2.
- **C3** (`fabricengine/template.yaml` `warp_exclude`, the reinterpretation ID in `reinterpret.go`, `reinterpret_test.go`) builds G2's exclusion. The new ID is forced so that existing hubs take the new path.
- **C4** (`heddlecli/importpattern.go`, `cli.go` registration, `doc.go`, the `slugField`/`finishWrite` change in `verbs.go`, the integration subtest) builds Q3. The `finishWrite` signature change is forced by the import verb's result fields.
- **C5** (`heddlecli.ChangeStoreAndRender`, `loomcli/localpattern.go` plus test, `landingshed` `Deps.ApplyLocalPattern` and `finalize`/`finalize_handoff` apply and notice, `doc.go`, `envkit` nilLegal) builds Q5.
- **C6** (`loomshed/patternplan.go` local exemption, `gates_test` row, `loom-plan-checks-spec.md`) is forced by C5.
- **C7** (pattern directive stencils, `pattern-fragment-changes`, the darn make-change fragments, loom rubric and plan-format stencils, `loom-discussion-spec.md`) is forced by G3 and C5.
- **C8** (`loomcli/raddlecontext.go` switch to `ReadRules`, `raddle-proposal-spec.md`) builds G3 for raddle's live-entry check.
- **C9** (strand seams moved to `landingstrands.go`, `markTaskDone`/`pushRecords` moved to `finalize_handoff.go`, the `filelength_test` ratchet) is forced by PATTERN-file-length. The commit message a50012ed explains it.
- **C10** (`docs/overview.md`) and **C11** (`pattern/PATTERN-heddle-instructions.md`, `pattern/PATTERN-sole-parsers.md`) are doc updates forced by C1, C2 and C5.

**Per decision:**
- G1: no change needed; the committed form is untouched (C1 keeps `ReadOverview` for committed-only checks).
- G2: C2, C3.
- G3: C1, C7, C8.
- G4: already built; C1 reuses `TreeDirs`.
- Q1: C1, C2.
- Q2: C2. Shape and size limits are enforced on every store write; patternlint keeps reading the committed form alone by design.
- Q3: C4 for any repository. Loomyard's own move is not made; see the finding below.
- Q4: C1 (`ReadRules`: the committed form wins).
- Q5: C5, C6, C7.

No change lacks a trace, and the range carries no `Pattern-Departure:` trailer.

**Findings:**

1. MEDIUM, `decision`, `_lym/landing/summary.md:43-44`. **Q3 is only partly built: loomyard's own `PATTERN.md` and `pattern/` are not moved.**
   - The goal names "The move of an existing repository's committed PATTERN entries into heddle, loomyard's own `pattern/` included, by script."
   - The diff ships only the generic verb, `internal/heddlecli/importpattern.go`. The summary says "LoomYard's own `PATTERN.md` stays committed … left to the operator."
   - That is the writer's own call to defer, not a recorded ruling. Running the import changes the hub-wide store, and removing the committed files is a repository change, so both are the parent's or operator's to decide.
   - Fix: leave the code as is and defer to the run's parent. The parent either rules that the verb settles Q3 for loomyard, or files the move of loomyard's own PATTERN as a board note for a new task.

No tool calls made; my inherited context held everything this lens needed. I created no throwaway repositories.
