```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 doc edits in `machineusage.go` (file header and `knownHubAccountDirs` doc) against their sibling comments.

no findings

The changed text agrees with each sibling I can see in context:
- The `accountUsage` doc says "inside an area, only the told worktree's own hub counts".
- The `recordedHubAccountDirs` doc and its early return (`if err != nil || inside { return nil, err }`) leave only the own directory.
- `knownHubAccountDirs` then appends `c.worktree.AccountDir`, so "returns only the told worktree's own" holds.
- The new header clause ("inside an area only the own hub's") matches all three.

I found no twin left unchanged. The package doc was already updated by the reviewed diff, per the review.

Tool calls made: none; my context already held the changed file.
