```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F8 fix (commit `7e2306043`).

no findings

- The move of `needsGitHubOnDisk` is verbatim, doc comment included. It stays a method on `*Finalize` in package `landingshed`, so its callers still resolve.
- `finalize_pr.go` already imports `beamsetting` and `pullrequest`. The earlier gate over `./cmd/lym` and `./internal/landingshed`, run on the moved code, passed with 0 failures, so dropping the `pullrequest` import from `finalize.go` breaks nothing. The only later committed change is the header comment.
- The ratchet entry of 1722 matches `wc -l` on `finalize.go`. The red check failed as expected at 1723 lines, and the tree was clean after the restore.
- No test or branch was added, and no behaviour changed.

Tool calls:
- `git show --color-moved=plain --stat -p 7e2306043; git status --short`: my context held the edits but not the committed diff, which I needed to confirm the move is verbatim and nothing else went into the commit.
