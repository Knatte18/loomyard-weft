```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging F8's proposed change (move `needsGitHubOnDisk` to `finalize_pr.go`, lower the ratchet entry, update the summary).

no findings

Tool calls:
1. `git show 35fadfa5:cmd/lym/filelength_test.go` and `:internal/landingshed/finalize.go | wc -l`, chained with a `git grep` that failed on its pathspec. My context lacked the merge-base figures behind the summary's "drops from 1819"; both the entry and the line count are 1819.
2. `git grep` for `needsGitHubOnDisk|finalize\.go` over `docs internal cmd`. My context lacked references outside the Go files already searched; the output was too large to show whole.
3. `git grep` for the same names, excluding `docs/research`. This narrowed call 2 and showed no doc or `PATTERN` reference that places the function in `finalize.go`.

I created no throwaway repositories.
