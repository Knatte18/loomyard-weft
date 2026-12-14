```yaml
lens: fix-affected-set
outcome: reported
```

Task: check through the fix-affected-set lens that the F16–F18 changes cover every member of each finding's set.

Unchecked findings: none.

no findings

- **F16:** the `moveOwnRef` calls in `hostmerge.go` and `hostgit.go` all build their reason from `hostRunReason`. Card 4's mark paragraph covers them.
- **F17:** no other plan card reads the pair branch through `Open`. The landed `PairOwnBranch` callers you searched all use `NewTopology`.
- **F18:** I found no other plan site with the `IsCommit` or path-form gap. I also tried `git reset HEAD~1...HEAD`, a spelling `rev-parse --verify` rejects. git 2.53.0 refuses it without a trailing `--` and moves nothing, so it opens no path-form hole.

Throwaway repository created and removed: `.scratch/gitcheck-fix-affected-set`.

Tool calls:
1. Ran `git rev-parse` and `git reset` on `HEAD~1...HEAD` in the throwaway repository, since my context had no evidence of how git handles that spelling.
2. Searched the plan and the ref writers in `fabricengine`; my context had only the caller searches. The plan half failed on pattern complexity, and the ref-writer half returned results.
3. Removed the throwaway repository.
4. Reran the plan search over the cards my context did not hold.
