```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the change set the fixer made for F1, F2 and F3 (prose and docs only; no code, signature or test changed).

1. **LOW** — `contracts/stencils/darn/darn-fragment-report.md`, "With no parent, delete it before you end the run, and name in the report the commit that holds it."
   - Case: no parent, and the operator must run a Go probe. The writer commits it, deletes it, and names that commit in the report.
   - Landing squashes by default (`internal/landingshed/template.yaml:2`, `squash: true`), so neither the program nor the named commit reaches the parent branch's history. The operator, who has not run it yet, may be unable to `git show` it from the parent.
   - I did not verify whether an archive tag keeps the task branch tip, and so the commit, reachable (`internal/landingshed/finalize.go:902` mentions one for the run). If it does, this finding falls.

2. **LOW** — same file, the unchanged sentence "a run whose task asks for no other change commits the report alone."
   - A run that commits the Go probe and later deletes it has made two commits besides the report.
   - The new "one exception" wording covers only the "Commit no raw data" sentence, so the two read as conflicting. Only the finished diff holds the report alone.

Checked with no finding:
- The seven quoted bullets in the P1 bench report match `block-v2.md` at `81f3798b9` word for word.
- In the glyph report, the kept sections are intact, and nothing kept points at a deleted section.

Tool calls:
1. Diffed the quoted bullets against `81f3798b9` and read the tail of the glyph report; my context did not show the result after the moves and edits.
2. Listed the landing packages under `internal`; landing behaviour was not in context.
3. Grepped `internal` for squash; same reason.
4. Grepped the landing packages for the merge options; same reason.
5. Read the `squash` default and the archive mentions in `internal/landingshed`; same reason.

No throwaway repository created.
