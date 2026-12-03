```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 change set, rerunning the searches behind the set-shaped findings.

**Findings left unchecked:** none of the set-shaped ones I identified (F1, F2, F5, F10). F6 and F9 are also about index entries; I didn't rerun their searches, and F6's fix changes only the stated rule. F4, F7, F8, F11 and F12 each concern a single site.

**Result:** no findings.

- **F5:** the search for docs-run, docs-bench and docs-profile wording outside `docs/research` shows no remaining claim that a docs run or bench makes bench pairs. The other hits are paths, test fixtures and the `DocsProfile` declaration.
- **F10:** the only `by` values the last search left without `model unknown` or a clear model form are two `Sonnet agent` lines, which name the model.
- **F2:** the descriptions of the report preamble that tell the darn writer to open a report with it (the stencil, `darnengine/doc.go`, both places in `spec.go` and the const comment, `runprofile/doc.go`) now carry the "when the index defines one" condition. The `PATTERN` entries and the research check are about this repository's own index, so they need no condition.
- **F1:** the added lines in the branch's other changed tests showed no further assertion on a stencil's static prose. That output was filtered and cut to its first 60 lines.

Tool calls (no throwaway repositories created):

1. `git grep` for docs-run and docs-bench wording: my context's search covered only some directories and one phrasing.
2. `git grep` tally of `by:` lines lacking a model: my context had searched only for the two exact values.
3. `git grep` for preamble descriptions across Go, markdown and YAML: the earlier search was limited to some trees and predated the edits.
4. `git diff` of the branch's added test lines: my context did not show the other changed tests.
5. `git grep` of `by:` lines with a tighter model pattern: call 2's filter could hide a run slug that contains a model name.
