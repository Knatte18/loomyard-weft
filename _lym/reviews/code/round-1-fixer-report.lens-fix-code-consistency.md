```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F3 fix against its siblings and the sets it had to cover.

Unchecked sets: none.
- **F1:** the other shipped texts in `contracts` and `internal` hold no second operator-run or `.scratch` passage.
- **F2:** every bench report the review named now links to the quote. The other hits are `docs/research/README.md` entries, preamble outcomes and mentions of an earlier or tuned block, and none points at a deleted block v2 file.
- **F3:** nothing links into the removed glyph audit sections. The only other references are the index entry and the new sentence.

Findings:

1. **LOW**: `contracts/stencils/darn/darn-fragment-report.md`, the line "a run whose task asks for no other change commits the report alone" (now line 15).
   - It disagrees with the new passage, which has such a run also commit a program that must be built and delete it later.
   - The finished tree holds the report alone, but the branch's commits do not.
   - The new "one exception" sentence is attached only to the "Commit no raw data" line, not to this one.
2. **LOW**: same file, the new line "With no parent, delete it before you end the run, and name in the report the commit that holds it."
   - The named commit is a task-branch commit, so it may not be reachable from the parent branch if the landing squashes.
   - A squash path exists (`internal/beamsetting/beamsetting.go:268`, and `--squash` in `internal/fabriccli/merge_verbs.go`).
   - I did not check which landing mode is the default, or whether archived branches keep the commit reachable.

Tool calls:
1. Grep of `contracts`, `internal` and the docs indexes for operator-run, `.scratch` and raw-data wording; my context had no tree-wide result for these.
2. Grep of `docs/research` for block v2 and reading block outside the edited reports; my context only had the `v2` and code-review reports.
3. Grep for links to `glyph-audit-2026-10-17`; no such search was in context.
4. Grep for "squash" in Go sources; the landing behaviour was not in context.
5. Grep for "squash" lines in the merge and landing files; call 4 only listed file names.
