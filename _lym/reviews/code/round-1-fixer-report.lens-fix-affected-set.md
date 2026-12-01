```yaml
lens: fix-affected-set
outcome: reported
```

no findings

The search covered the whole repository, excluding `.git`, `_lym` and `.lym`. No old name `swapPushRecorder` or `SwapPushRecorderForTest`, and no "swapped push seam" wording, remains in code or comments.

Two hits are not the fixer's to change:
- `internal/fabricengine/commit.go:49` says "tests swap it for a recorder" about the `spawnDetachedPushFn` seam. That is still true, because `coalesce_test.go` swaps the seam directly in two rows.
- `docs/research/turns/.../calls.tsv` records past tool calls. It is a measurement record.

Tool calls made: 1
- One repo-wide case-insensitive grep for the old names and "swap" wording near push or recorder. My context held the earlier grep over `internal/` only, so it did not cover docs or non-Go files.
