```yaml
lens: fix-code-correctness
outcome: reported
```

Task: code-correctness check of the fixer's change set.

No findings.

The change set is one comment edit in `internal/burlerengine/doc.go` (commit 5c310f367). No code branch, signature, caller or test changed.

I compared the new wording with `namedByAmendment` using `06-card-slug.md`. The code tries `06-card-slug`, `6-card-slug` and `card-slug`, the three spellings the comment names. Each must be a whole token of an amending text and at least 4 characters long, as the comment says.

Tool calls: none.
