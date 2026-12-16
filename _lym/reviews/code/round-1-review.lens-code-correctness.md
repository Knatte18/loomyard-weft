```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each function and branch the diff adds or changes with a concrete input.

**What I checked**
- `TestLoomRubrics`, new branch `tt.commentSkill != "" && !strings.Contains(got, tt.commentSkill)` (`contracts/stencils/rubric_test.go:108-110`):
  - **`loom-rubric-code-review` row, current tree.** `commentSkill` is "`` `scribe:code-quality` ``", backticks included. The rendered text holds that string at `contracts/stencils/loom/loom-rubric-code-review.md:82`, so `Contains` is true and nothing is reported. Correct.
  - **Same row against the base text.** `git show fc99302…:…/loom-rubric-code-review.md | grep scribe` (already in context) returned nothing. `Contains` is false, so `t.Errorf` fires with the rubric name and the skill. Correct: the row fails on the old text.
  - **Empty value, the three other rows.** The `!= ""` guard short-circuits, so no check runs and no false error appears. Correct.
  - **`ReadRubric` failure before the branch.** That path ends in `t.Fatalf` at line 91, so the branch never sees an empty `got`. Correct.
- Table rows (`rubric_test.go:54-57`): each literal has five fields in declared order, matching the struct's new `commentSkill string` field, and it compiles by position. Correct.
- Stencil edit (`loom-rubric-code-review.md:82-83`): the new text has no `{{`, `}}` or marker. Template parsing in `ReadRubric` and the marker allowlist check are unaffected. Correct.

**Findings**

None.

**Tool calls**

None. Everything needed was already in context: the test file, both diff pieces and the base-rubric grep.

**Throwaway repositories**

None created.
