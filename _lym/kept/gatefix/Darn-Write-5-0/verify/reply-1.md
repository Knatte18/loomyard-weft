Fixed both comment-format failures in one commit, `fix: break the farm provisioning and failure report comments at sentence boundaries`:

- `internal/farmserve/provision.go`: the file header's first line, which reached 120 characters, is split at the colon into two lines.
- `internal/gatecli/failurereport.go`: the wrapped comment on `tierFailedRun` is broken at the sentence boundary, one sentence per line.

`lym gate test --gate darn-write` then ran tier1 (1355 passed, 0 failed) and the tier0 guards (177 passed, 0 failed).
No failure was left, and the worktree is clean.
