Fixed all three comment-wrap failures, in one commit (`fix: break farmserve comments at sentence boundaries`):

- `internal/farmserve/doc.go`: the PATH, SHELL and LANG sentence is now two sentences, one per line.
- `internal/farmserve/runner.go`: the `runShell` comment and the `runRequest` comment are each split at sentence boundaries.

`lym gate test --gate darn-write` then passed: tier1 203 passed, 0 failed, 2 skipped; guard tier0 165 passed, 0 failed.

Nothing left unfixed.
