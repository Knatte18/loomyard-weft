```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over the fixer's change set (F1–F9).

**Findings**

1. LOW — `internal/loomcli/stripnotebooks.go` error branch (F3).
   - `StripChanged` returns `nil, err` from its list, stat, read and parse failures, and only the write failure returns a non-nil `rewritten`.
   - On those early failures the envelope now carries `"stripped": null`. On a success with no rewrites it is `[]`.
   - Evidence: `changed.go` lines 92-128 return `nil`; line 134 starts `rewritten := []string{}`.
   - Consumers that expect a list under `stripped` can see `null`. Nothing in the diff tests this envelope.

2. LOW — `internal/gitrepo/treereads.go` `FilteredFileAt` (F1).
   - No test pins the filtered read.
   - Reverting `LintCommitRange` to `FileAt` keeps every test green. The LFS defect is the review's only MEDIUM, and the fix's own red-check list does not cover it.
   - The rubric's critical-case clause does not clearly apply, since the break gives a wrong finding rather than lost data. I report it as a gap and not as a blocker.
   - `cat-file --filters` reads `.gitattributes` from the worktree or index, not from `HEAD`. That is the same form a checkout gives, so it is correct for the gate.

3. LOW — stale doc comments after F2 (`internal/notebooklint/changed.go`).
   - The `StripChanged` doc says "A notebook that is no notebook's JSON fails the call before any notebook is rewritten".
   - The `LintCommitRange` doc and the `Finding` doc say "no notebook's JSON".
   - The same error path now also refuses an nbformat 3 notebook. The `stripnotebooks.go` Long help says the same.
   - The `WayForward` text was updated for this, but these comments were not.

4. LOW — `WayForward` wording.
   - The new string reads "...; then clear the outputs with `…`, which clears … alone, then commit the cleared notebooks". It has two "then"s, which is clumsy but correct.
   - The command and the `--base` argument are intact.

**Checked, no defect**

- **nbformat check (`notebook.go`).**
  - Input `{"nbformat": 3, "worksheets": [...]}`: the key decodes to `json.Number("3")`, `Int64` gives 3, and 3 < 4 returns the error. Both `holdsOutputs` and `stripOutputs` propagate it.
  - A float such as `4.0` makes `Int64` fail, so the check is skipped. A missing key is skipped. A top-level `null` decodes to a nil map and indexing it is safe.
  - Every existing test row carries `nbformat: 4` or no key. The tier0 and tier1 runs passed.
- **`Nbformat3_IsAnError` test.** It was red-checked by the fixer: with `minimumNbformat = 0` it fails, and without the check `stripOutputs` returns `nil` with no error.
- **F8 integration test.**
  - Paths sort as `work/edited.ipynb` before `work/zbroken.ipynb`. The refused-strip subtest therefore reads `edited` first and only then errors on `zbroken`.
  - A strip that wrote as it went would rewrite `edited`, and the "untouched" assertion would fail.
  - The lint order `[edited, zbroken]` and the `findings[0]` check match the sorted order.
  - Every `broken` to `zbroken` rename is consistent across the file.
- **`LintCommitRange` call.** The signature `(content, found, err)` matches `FileAt`, so the swap compiles. The package builds and tier0 and tier1 are green.

**Calls made**

None. The context already held every file in its changed form.
