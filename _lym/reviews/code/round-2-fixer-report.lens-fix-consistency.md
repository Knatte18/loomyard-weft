```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F8 change set, the `needsGitHubOnDisk` move, the lowered ratchet entry and the summary bullet.

no findings

- The callers in `finalize.go`, `finalize_queue.go` and `finalize_batch.go` are in the same package, and no code comment or doc the search turned up in `landingshed` places the function in `finalize.go`.
- The `finalize.go` header's pointer to `finalize_pr.go` still holds, and the added sentence in the `finalize_pr.go` header matches the moved function.
- The ratchet entry of 1722 matches the file's `wc -l`.
- The summary bullet's "from 1819 to 1722" matches the entry at the merge base and the entry now.
- The `docs/research/**` hits on `finalize.go` line numbers that I saw are in benchmark and measurement records, which need no update.

Tool calls (2 of 6):
- A repo-wide grep for `needsGitHub` and `finalize.go`: my context lacked the references outside the files read.
- `git show` of the merge base's `filelength_test.go` and `git show --stat HEAD`: my context lacked the base value of 1819 and the file list of the commit.

I created no throwaway repositories.
