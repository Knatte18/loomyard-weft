```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by the F1 and F2 fixes.

no findings

What I traced:
- **F1, `resumeAttempts`:** an edited done card returns an error, which `Run` reports through `stopOn` before any probe or save. The post-batch rewrites (bind and drift) reach the batch's own cards or cards not yet built, so a crash between a rewrite and the save should not cause a false refusal of a done card. I inferred this from the call-site comments and card dependency order, not from reading `BindHandles`.
- **F2, `beginBatch`:** a `fixCommitLines` failure after the batch record is set in memory persists nothing, because `stopOn` does not save, so the retry reads the lines again. A plan conflict returns before the append, and later new batches read an empty range, so no line is duplicated.
- **Tests:** both new assertions were shown to fail with their code removed. The range-honouring `fakeGit.CommitLog` is sound for its fixed-width counter ids.

Extra tool call:
- One grep of `stopOn` in `internal/weaverengine` and the rewrite and restamp sites in `internal/runplan/postbatch.go`: my context held neither.

I created no throwaway repositories.
