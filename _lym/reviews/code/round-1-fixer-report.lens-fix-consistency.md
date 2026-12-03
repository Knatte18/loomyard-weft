```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the F1 and F2 change set.

1. **LOW**: `internal/gatecli/farmroute.go`, the `farmBar` doc comment line F1 cut to "Nor may it run in a plain git worktree of a hub's repository."
   - **Summary:** The same reason F1 removed here still stands in the twin comment in `runTest`.
   - **Evidence:** `internal/gatecli/run.go:198` reads "A farm run ships the tree of the hub's worktree, so a plain worktree's tiers run on this machine." The code disproves this: `runFarm` builds `worktreeTree{root: e.request.root, ...}` (`farmroute.go:246-247`), and in a plain worktree `request.root` is `plainRoot` (`run.go:75-77`, `run.go:109`). The review's F1 `fix` said to leave this line alone unless a true reason turned up, since it predates the diff. The two comments on the same rule now disagree: one gives no reason, and the other gives the rejected one. Cutting the "A farm run ships..." clause there, or deleting that comment line, would align them.

I found nothing else. `doc.go` (the lines on a plain worktree staying local), the bar's message, the `TestFarmBar` row, and the F2 additions to `TestGateTest_UnsetDirFollowsTheAnchor` (its new comment, and the later `-C` and no-target calls that now run with the farm on) agree with the changed text.

Tool calls: none. My context already held everything the lens needed. I created no throwaway repositories.
