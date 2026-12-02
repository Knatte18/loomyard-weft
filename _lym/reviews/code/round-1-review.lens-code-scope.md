```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions (amended board entry, Goal points and Added entries)**
- G1 — One shared name for the implementer row, `Weave`.
- G2 — Rename the row `Webster` to `Weave`.
- G3 — The overview and the board show the implementer beside the row: `Weave · Weaver` or `Weave · Webster`.
- G4 — `weaving-glossary.md` marks `weaving` as taken by the row, and lym's glossary gains the row's term.
- G5 — The rename runs as its own task, mechanically and alone. This is a process point, so the diff has nothing to build for it.
- A1 — Added entry "Scope widened: recipe config follows motif and jacquard". It was withdrawn by A2, so nothing should build it.
- A2 — Added entry "Scope narrowed back": no config file or key moves, no refusal of `tapestry.yaml` or `loom.discussion`, and no hand moves named.

**Changes → decision**
- C1, the row constant and the recipe rename → G1/G2. It covers:
  - `loomshed.NameWeave` and the recipe edges in `contracts/recipes/jacquard-recipe.yaml` and `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml`.
  - `interruptpolicy.go`, the drift row constants and `fixRoute`, `drivewiring.go` `JudgesFirst`, and the refusal texts in `decision.go`.
  - The way-forward texts in `websterengine` and `webstercli`, the help text in `loomcli/cli.go`, and comments in `loomrecipe`, `shedrecipe` and `loomengine/tapestry.go`.
- C2, the test renames across `loomcli`, `loomrecipe`, `loomshed`, `driftengine`, `websterengine`, `reportengine` and `battencli/dobbyreading_test.go` (including the fix commit) → forced by C1.
- C3, the doc, spec and stencil renames → forced by C1. Files: `role-beams.md`, `loom-plan-spec.md`, `loom-status-spec.md`, `parent-directive-parent.md`, `docs/overview.md`, `docs/sandbox-hub.md`, `SANDBOX-CORE-SUITE.md`.
- C4, `reportengine` `legacyImplementerRow` and its timing row → forced by C1, since landed history still names `Webster`.
- C5, `boardengine.RunStatusShowing`, `RunStatusProducer` reading only the producer field, and the loom commit-status `Implementer` seam with its test row → G3 (board).
- C6, the batten overview `ChildImplementer`, `resolveChildImplementer` and its test row → G3 (overview). Pulling `pairImplementer` out of `fixerTimeout` is forced by the shared seam.
- C7, `weaverengine.Implementer.Title` → G3.
- C8, the new sentences in `implementer-spec.md` and `docs/overview.md` on the shown implementer → G3, as docs forced by C5 and C6.
- C9, the `weaving` row and the `weave, binding` Close entry in `weaving-glossary.md`, plus the `Weave` and `implementer` terms in `heddleengine/glossary.md` → G4.
- C10, the `weaver` row in `weaving-glossary.md`: "a board note (F13) for a cold-start implementer" becomes "the cold-start implementer … Either runs the `Weave` row" → the added clause traces to G4; dropping the board-note wording traces to nothing (see F2).
- C11, the board skill's `SKILL.md` example changed to `Plan-Write`, with the implementer line added → forced by C1 and G3.
- C12, the comment on the `implementer:` key in `internal/loomengine/tapestry.yaml` → forced by C1. No key, value or file moved, so A2 holds.

**Decision → changes**
- G1: C1.
- G2: C1–C4, C11, C12. The rename is incomplete in places (F1).
- G3: C5–C8, C11.
- G4: C9, C10.
- G5: no diff needed.
- A1: none, correctly, since it was withdrawn.
- A2: met. The diff moves no config file or key and adds no refusal of `tapestry.yaml` or `loom.discussion`. `_lym/landing/summary.md` names no hand moves; it only records the recipe-config rename as left out.

**Findings**
- F1 — LOW, class `scope`, `internal/driftengine/doc.go:283`. G2 is not finished in the drift package doc. It still says the fix route is "otherwise `--to Webster`", while `fixRoute` now returns `weaveRow` (`internal/driftengine/verify.go`, diff hunk `-websterRow +weaveRow`). Evidence: `doc.go` lines 280–284 as read.
- F2 — NIT, class `scope`, `docs/reference/weaving-glossary.md:103`. The `weaver` row also drops "a board note (F13) for a" and recasts Weaver as the shipped cold-start implementer. That correction is unrelated to the row name and nothing in the amended entry asks for it. Only the added "Either runs the `Weave` row" traces to G4. Evidence: diff piece 006, line 305.

Tool calls: none.

No throwaway repositories created.
