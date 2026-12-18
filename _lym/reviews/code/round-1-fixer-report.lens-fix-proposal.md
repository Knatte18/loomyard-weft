```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F1 and F3).

no findings

What I tried against each:

- **F1, a wrong answer could still pass:** `darn.yaml` is seeded with no tree at that point, so a scoped `./tools/...` answer can only come from `hardener.yaml`. The red check with the hardener branch disabled failed on exactly this assertion.
- **F1, the extra `tools/h.go` commit could disturb later steps:** the later tree-scope step still commits `tools/a.go`, and its diff stays wholly under `tools/`. The risk-budget step ranks `core/`, which `tools/h.go` does not touch. The full tier 1 run of `internal/loomcli` passed.
- **F1, the base's second assertion (after `darn.yaml` changes) is not restored:** the one restored assertion already fails when `recipeTrees` reads `darn.yaml` for a hardener run, so I found no concrete break that only the second one would catch.
- **F3:** `loomcore.LocalBranchRef(branch)` returns `"refs/heads/" + branch`, so behaviour is unchanged. My parent's earlier search showed no other hand-built join of this kind in the package's non-test files.

I made no tool calls and created no throwaway repositories.
