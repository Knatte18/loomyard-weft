```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Each critical behaviour and the test that pins it**

- **The gate refuses a changed notebook that holds outputs, in both the round and darn forms, before any command runs.** Pinned by `TestVerifyGate_RoundScenario`, subtest "fails a notebook the branch changed…" (`internal/loomshed/verifygate_integration_test.go`, diff lines 265–291). It checks the failure, the strip way forward over the parent, the darn failure, and that the verify logs did not change.
- **The gate never judges a notebook the branch left alone.** Pinned by the same subtest, which asserts `theirs/other.ipynb` is absent from the findings.
- **The gate passes once the changed notebook is lean.** Pinned by the same subtest's final `runGate`.
- **The lint names exactly the changed notebooks that hold outputs or are not JSON.** Pinned by `TestChangedNotebooks_OverARepository`'s lint subtest (`internal/notebooklint/changed_integration_test.go`, diff lines 521–536). It does an exact `slices.Equal` on the files, so the untouched notebook is excluded.
- **The strip never rewrites a notebook the change left alone.** Pinned by `TestChangedNotebooks_OverARepository`, subtest "a strip from the base…", which reads `theirs/other.ipynb` back byte for byte (diff lines 562–564).
- **The strip clears committed and untracked changed notebooks.** Pinned by the same subtest (`work/edited.ipynb` and `work/new.ipynb`).
- **The strip clears outputs and execution counts and keeps all other content: markdown cells, metadata, number text such as `1.50`, non-ASCII text, unescaped `&lt;`/`&amp;`, sorted keys, one-space indent, trailing newline.** Pinned by `TestStripOutputs`'s rows (`internal/notebooklint/notebook_test.go`). The row `OutputsAndCount_ClearedAndRewrittenAsNbformatWrites` compares the exact bytes to the literal `leanNotebook`, which carries all of those features.
- **A lean notebook keeps its bytes, so an untouched-but-listed notebook is not churned.** Pinned by `TestStripOutputs/LeanNotebook_ReturnedByteForByte`.
- **A changed notebook that is not JSON makes the strip fail before any notebook is rewritten.** Not pinned:
  - The subtest "a strip refuses a changed notebook that is no notebook and rewrites nothing" passes whatever the write order.
  - The broken notebook `work/broken.ipynb` sorts before `work/edited.ipynb`, so a strip that wrote each file as it went would still fail before reaching `edited`.
  - See Finding 1.
- **Lint and strip agree on the same notebook set (the pair parity claimed in `PATTERN-gate-slot`).** Pinned by `TestChangedNotebooks_OverARepository`, subtest "the lint passes the committed lean notebooks", after the strip and commit.

**Findings**

1. **Severity:** LOW. **Class:** design.
   - **Location:** `internal/notebooklint/changed_integration_test.go`, subtest "a strip refuses a changed notebook that is no notebook and rewrites nothing" (diff lines 517 and 538–545).
   - **Summary:** The subtest cannot fail on a partial rewrite. Paths are sorted, and `work/broken.ipynb` sorts before `work/edited.ipynb`, so a strip that wrote as it went would hit the error before touching `edited`. The read-everything-then-write design of `StripChanged` (`changed.go`, diff lines 412–449), which its doc comment and the change description both claim, is therefore unpinned.
   - **Fix:** Name the broken notebook so that it sorts after a notebook holding outputs, for example `work/zbroken.ipynb`. Rename it the same way in the later `write` and in the lint's expected list.
   - **Evidence:** `changed.go` diff lines 408–410 (`slices.Sort`) and lines 434–437 (error return inside the read loop); test diff lines 517 and 542.

2. **Severity:** LOW. **Class:** consistency.
   - **Location:** `internal/heddleengine/store_test.go:189`, the row `{"lym-notebooks", "agents-file", "## Edit a Jupyter notebook only when your task names it", false}`.
   - **Summary:** The row adds an assertion on the static prose of a shipped agents-file entry: it pins the heading's exact words.
     - The row itself is forced, because the table's length check (`len(ordered) != len(tests)`, store_test.go:197) requires every shipped entry.
     - The table already offers `levelOnly: true` to "leave its words free" (store_test.go:178), which checks only the level-two marker.
   - **Fix:** Write the row as `{"lym-notebooks", "agents-file", "## ", true}`.
   - **Evidence:** store_test.go:175–216.

No narrow test the diff adds could be folded into a broad test that does not already hold it:
- The notebooklint integration steps share one repository walk.
- The loomshed case is a step of the existing round scenario.
- The not-JSON check is a subtest inside `TestStripOutputs`.

No throwaway repositories were created.

Tool calls:
1. Read `internal/heddleengine/store_test.go` lines 170–230. My context had only the diff's single added row, not the table's length check or the meaning of its `levelOnly` flag.
