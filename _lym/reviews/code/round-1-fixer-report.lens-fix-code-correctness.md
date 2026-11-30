```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the fix change set for code correctness and for added or merged tests.

The code changes hold. In `createHub` and `readStandingHub`, the late-hub refusal has the same condition and refusal text as the pre-probe path, and the failed create runs no teardown. `IsEarlierLayoutLockFile` gives the same answers as the deleted engine function and the old inline condition. All callers of `HubWorkWayForward` are updated. The added F2 branch has no test, which the review did not ask for.

Findings, all in commit 357410ad6:

1. **MEDIUM: code-side stale tracking drop is now unguarded.**
   - Changed text: the deletion of `TestAdd_DropsStaleTrackingRef/"a warp branch deleted on origin"` and of `TestAdd_AdoptOnly/"drops the tracking ref of an adopted local task branch origin lacks"`.
   - These were the only tests that checked the code repository's tracking ref and upstream setting are dropped. The grep for `requireTrackingStanding(t, h.PrimeWorktree` over all `_test.go` files now finds nothing.
   - An engine regression in `s.facts.CodeAbsentOnOrigin`, or in the code arguments of `dropStaleOriginTracking`, fails no test I found.
   - The commit's Loosened-Check line names "the records-side drop" as the holder, and that does not run the code side.

2. **MEDIUM: the diverged warp leftover refusal has no engine test.**
   - Changed text: the deletion of `TestAdd_WarpLeftoverRefusedAtPreflight`.
   - No remaining hub test gets `*ErrRemoteLeftover` for a code branch. `requireRemoteLeftover` is now called only with `weftBranch`.
   - The path `judgeWarpLeftover` → `facts.JudgeErr` → refusal before any mutation (`leftoverDivergedWarp`, `remoteleftover.go:236`) is held only by a core row over a made-up error and by the message test on a hand-built value.
   - This is the same kind of engine-mapping loss that F5 raised.

3. **MEDIUM: the merged F5 stop table asserts less than the subtests it replaced, with no Loosened-Check line.**
   - Changed text: `TestAdd_AdoptOnly/"answers a stop with its typed error and creates nothing"`.
   - The old "weft an archive tag covers" subtest, and the base "task branch gone" subtest it restores, called `requireNothingCreated`: no code worktree, no records worktree, no local code branch, no local records branch.
   - The table checks only that the task worktree is absent. An add that left a records worktree or a local branch behind on these stops would now pass, despite the subtest's name saying "creates nothing".

Tool calls:
1. grep of `runRule` for refusal handling: `runRule`'s body was not in context. The grep returned nothing.
2. grep of tests for leftover and tracking-drop holders: the remaining holders across packages were not in context.
3. grep of `CloneVerdict`, `cloneBeforeHubStop`, `Refusal.Error` and `leftoverDivergedWarp`: needed to compare the late-hub refusal with the core's path.
4. grep for upstream assertions on adopted branches: needed to check the deleted `LiveLocalWeftAdoptsDivergedWarp` case. `fabriccli/adoptremote_integration_test.go:344` still asserts it, so that is not a finding.
