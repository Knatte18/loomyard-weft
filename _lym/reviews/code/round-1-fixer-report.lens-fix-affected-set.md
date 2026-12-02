```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F1 (`cost_line` definition sites):** The spec has two cost lines. Line 60 is the part's `cost_line`, now updated. Line 65 is `cost.line`, the whole-split figure, which the stencil and rubric don't tie to a part's split reason, so it correctly stays as it was. No other file repeats the old wording.
- **F3 (pinned `code-tests` sentence):** The sentence dropped from the `wantSentences` map is still present in `internal/lenses/template.yaml:316`, so the lens text keeps it. Nothing else pins it in a test.
- **F2 and F4:** Left unchecked. F2's set was already covered by the fixer's own red-check, and F4's blast radius is a single line.

Tool calls:
1. grep for "what the figure rests on" across the repo, to find every `cost_line` and `line` definition.
2. grep for "A missing test for any other" across the repo, to find every pin or copy of that sentence.
