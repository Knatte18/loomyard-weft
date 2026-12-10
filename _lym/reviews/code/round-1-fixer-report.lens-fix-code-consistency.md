```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set for consistency with its siblings and with the sets the findings name.

No findings.

Sets I searched, one grep each:
- **F9, "verdict file" phrase:** the remaining hits are in `internal/sheddriver`. They refer to the tackler's verdict file, a different concept, so the rename needs no twin there.
- **F3, brief rubric:** its only consumers are the embed and registry rows in `contracts/stencils/stencils.go`, the `TestLoomRubrics` row, and a pointer comment in `loom-rubric-code-review.md`. None restates the old "one top-level marker" wording. `TestLoomRubrics` now covers the brief for `review_base`.
- **F8, `includeGitInstructions`:** it remains asserted in the settings golden. The `settings.go` field and the `doc.go` paragraph stay as they were, since F1 is not the fixer's.
- **F5, conditional fragments:** `ConditionalPassageStencils` lists exactly the two fragment stencils the review names. They are the only conditional passages defined in `spec.go`, and `darnwiring.go` is its only caller.

I left unchecked whether any test asserts the brief's rendered text elsewhere. The grep over `internal` and `contracts` found no such reference. The fixer's gate run over the five touched packages passed.

Throwaway repositories created: none.

Tool calls beyond context:
1. One combined `Bash` of four greps (`verdict file`, brief references, `includeGitInstructions`, the darn fragment names). My context did not hold repository-wide search results for those sets.
