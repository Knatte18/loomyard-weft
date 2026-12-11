```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal points it builds, and each Goal point to the changes that build it.

**Decisions** (the decision record has only a `## Goal`; it has no `Added after Discussion` entries and no `## Rulings`)
- G1a: a Sketch promotes with no `depends_on`.
- G1b: the board refuses a `depends_on` on a `raddle` task.
- G1c: drop the two texts that ask for it, the `ly:board` skill and `autonomy-kind-notice.md`.
- G2: when `RenderToDisk` fails after the save, return the saved write's result with a render warning instead of an error.

**Changes, each traced to a decision**
- C1. `checkRaddleWaits` (`internal/boardengine/sketch.go`) and its call in `boardCriticalSectionRollingBack` (`board.go`), plus the doc-comment line "It refuses a new wait on a raddle task." Builds G1b. It also covers G1a for the promote path: a Sketch that carries deps is refused unless promoted with `"depends_on":[]`.
- C2. `plugins/ly/skills/board/SKILL.md`: drops the paragraph and example that asked for a Sketch's dependencies, and adds the rule. Builds G1c.
- C3. `contracts/stencils/autonomy/autonomy-kind-notice.md`: drops the steps that read peers and promote with `depends_on`, and says to promote with none. Builds G1c and G1a.
- C4. `internal/boardcli/cli.go`, promote help: forced by C1. The old help told the caller to give a raddle task's dependencies in the promote, a step C1 now refuses.
- C5. `contracts/orchrole/orch-role.md`: forced by C1. It is not one of the two texts the Goal names, but its old lines told the orch to promote a Sketch with `depends_on` and to `set-deps` it, both now refused. The change description names it and gives this reason.
- C6. `internal/boardengine/doc.go`, Sketch paragraph: forced by C1. The old sentence said PromoteTo's depends_on is set in the same write, which no longer holds for a raddle task.
- C7. `sketch_test.go`, `TestDiscussedPromotion`: forced by C1. One row changes to expect the refusal and a `set-deps` refusal row is added. The already-a-task rows move to a darn task because a raddle task can no longer hold the dependency they need.
- C8. `board.go`: the `RenderToDisk` branch becomes `logger.Warn` and its doc comment is reworded. Builds G2.
- C9. The afterSave/rollback comments in `doc.go` and `runsettings.go`, and the pipeline note in `doc.go`: forced by C8, since rollback no longer runs on a render failure.
- C10. `board_test.go`, `TestRenderFailureAfterTheSaveKeepsTheWrite`: forced by C8.

No change traces to no decision.

**Decisions, each with the changes that build it**
- G1a: C1 and C3. The Sketch note's deps are already cleared by `MakeSketch` through `withoutRunFields`, at `sketch.go:59`.
- G1b: C1.
- G1c: C2 and C3.
- G2: C8. Built only in part; see F1.

**Findings**

- **F1 — MEDIUM, class `scope`, `internal/boardengine/board.go:271-275`.** G2 is only half built. The Goal asks for "the saved write's result with a render warning". The diff returns the result, but the warning goes only to `logger.Warn` and never into the result.
  - A Go caller such as `boardserve`, dobby or loom gets no warning at all.
  - A `lym board` caller reading the JSON output gets no `warning` key, though the CLI already reports warnings that way (`cli.go:255`, "a "warning" names steps left to the operator or orch").
  - Evidence: the diff hunk at `board.go` @@ -263; `internal/logger/logger.go:347` (Warn reaches only stderr and the trace file); the change description's "no write method's return type changes".

No tool calls made; my inherited context covered every item. No throwaway repository created.
