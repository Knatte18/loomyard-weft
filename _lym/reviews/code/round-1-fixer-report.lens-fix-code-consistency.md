```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that F2's and F3's edits to `_lym/landing/summary.md` agree with their surroundings and cover their sets.

Sets left unchecked:
- **F2** (tests the diff edits that the latest verification did not run): I listed the test files the diff edits, but I did not read the verification's own report. So I cannot confirm that `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` is the only one it skipped, integration-tagged tests included.

no findings

Notes on what agrees:
- **Blast radius:** `fabric` is a single word, as the Merge danger section expects, and it matches the fabric and push code the review names.
- **Cap and command:** `finalize.go`'s cap of 1546 matches `cmd/lym/filelength_test.go` and the file's line count.
- **Validator:** `lym loom validate-description` accepted the new section, including the `lym` command in the code block.

Tool calls:
1. `git diff --stat` of `50a312b15..77ef2fb2f` over tests and docs. My context held only the three-file reflow stat, not the list of test files the revert touches.
2. `grep` for "blast radius" and "To check by hand". My context did not show how the Merge danger values are defined.
