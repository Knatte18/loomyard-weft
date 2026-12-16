```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points in the decision record.

**Per change**
- C1, `contracts/stencils/loom/loom-rubric-code-review.md` hunk @@ -79,10: traces to G1. It also keeps G2 intact: the two context lines "A line width is never inferred…" and "A comment's line breaks and wrapping are never a finding…" are unchanged.
- C2, `contracts/stencils/rubric_test.go`: the new `commentSkill` struct field, the per-row values, the `strings.Contains(got, tt.commentSkill)` assertion, and the matching file-header and `TestLoomRubrics` doc-comment lines. This traces to **none**. The goal asks only for the rubric wording change and names no test. C1 does not force it either: no existing test read or asserted the replaced sentences, so nothing went stale. No commit in the range carries a `Pattern-Departure:` trailer.

**Per decision** (a decision record alone; no `Added after Discussion` entries)
- G1: replace the doc-comment/target-repository-conventions sentence and "This rubric checks compliance with the target repository's own standard, not loomyard's" with one sentence. It must say that new and changed comments follow scribe, and that the style of the surrounding code is never a reason to depart from it. Built by C1. The goal speaks of "new and changed comments", so the step from "doc comment" to "comment" is within scope.
- G2: the line-width and line-break sentences stay. Built (kept) by C1.

**Findings**
1. Severity LOW, class `scope`, location `contracts/stencils/rubric_test.go:51-52, 54-57, 108-110` (plus header line 4 and doc line 39).
   - Summary: the test change, the `commentSkill` field and its assertion that the rendered Code-Review rubric contains "`scribe:code-quality`", is something the goal does not license, and C1 does not force it.
   - Evidence: `_lym/discussion/decision-record.md:6` names only the rubric sentence replacement. `.lym/burler/review-719660165/diff/002-contracts-stencils.diff:9,19,27-37,45-47` shows the added test lines.
   - Fix: drop the `commentSkill` field, its row values, its assertion and the two comment lines that describe it.
   - Overlap: this same assertion also pins a stencil's static prose. That is a separate rule question under PATTERN-test-speed, and it belongs to another owner.

No tool calls made. No throwaway repositories created.
