```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (lens `fix-code-correctness`).

no findings

I traced these:
- **`isAutorun` / `endsWith`:** `.vscode` and `web/.VSCode` match the directory of a file pattern, and the lookalike paths still do not.
- **`autorunStop`:** the comparison failing, an approval that omits a file, a non-regular path at a later head and at the approved head, and the case where the parent already holds the work after a GitHub merge.
- **The under-lock check in `landUnderLock`:** both error endings, `keepOutOfBatches` with and without a queue entry, the retry pass, the joined-batch path, and `followTaskHead` writing the unchecked head while the lock is still held.
- **`autorun-approve`:** the strand and dirty-worktree refusals, and a failing dirty read.
- **The added test rows:** each depends on the behaviour it covers, judging by reading them; I ran no tests or red checks.

I created no throwaway repositories.

Tool calls:
- One grep of `finalize_batch.go` and `finalize_join.go` for merges and task head moves: my context did not show the batch leader's paths.
