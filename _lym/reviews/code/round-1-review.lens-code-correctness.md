```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function, branch and error path the diff adds or changes.

**What I checked, case by case**

- **`TestMenuScenario`, shared launcher recorder:** correct. One `CodeLauncher` swap is made at the top and restored by `t.Cleanup`. Only the numeric step launches, so `launched` ends with exactly one path.
- **"requires lym dir":** correct. "child" is added without `_lym`, and `Menu` takes the "no active worktrees" branch.
- **"excludes main":** correct. With `_lym` made in child and input "q\n", the only output is the listing line "1) child\n" (menu.go loop, then the `q` return). Dropping the launch loses no rule, because the numeric step still drives the `Spawn` branch.
- **"probes each worktree at its own anchor":** correct if the order holds. "anchored" and "child" are both active, and "1) anchored" relies on `List` returning worktrees by name. It reads `dotgit.ListWorktrees` and does not sort them itself, so this is an ordering assumption the old test did not make (child was gone in that step). "anchored" sorts before "child", so it passes only while dotgit reads the admin dirs in name order. I did not verify dotgit's order. The numeric step's "2) child — Task 2" rests on the same assumption.
- **"numeric selection":** correct. Input "2" picks `slugs[1]`, which is "child", and the launch is `container/child`.
- **`addChildWorktree` without cleanup:** correct. The worktrees go with `t.TempDir`.
- **`checkTaskPairStaysClean` steps 1 and 2 on one pair:** the steps pass, but the exclude assertion has a shared precondition.
  - `ExcludeAnchoredDir` writes to the common gitdir's info/exclude (gitexclude.go `resolveGitExcludePath`). After step 1, that file holds "/.vscode/".
  - Step 2 asserts the line is absent (`wantExclude` false) and the file unchanged. On a shared file, the absence check could only pass if the line were missing.
  - At base, the two steps ran on two pairs of the same repository, so base had the same shared-file order. The fold did not introduce this. I could not settle from the code why step 2 passes. Not counted as a finding of this diff.
- **`checkOverwritesTasksKeepsSettings` on the shared pair:** correct. It overwrites both files that step 2 left.
- **`checkTaskSlugOpensBareFolder`:** correct. It removes the pair's `.vscode` first, so the settings.json absence check after the ide.yaml load failure means something again.
- **`checkWindowCommandFollowsALaunch`, `checkPrimeNameFailureOpensBareFolder`:** correct on the shared pair. Planted files are removed on cleanup.
- **`checkBeamOpensBeamWorkspace`:** correct. `MarkBeam` runs on the shared pair. The cleanup now calls `RemoveLocal(l, child, true)`; the old call `Remove(..., remote false)` was local anyway.
- **`checkBeamWithoutReadableOriginOpensBareFolder`:** correct after b519421ae. It removes the beam file the earlier step wrote, so the "no beam workspace written" assertion starts from none. It leaves the origin record removed.
- **`checkSkipsTrackedVSCode` on the pair:** correct result, misleading premise (finding 2). The pair is now a marked beam whose origin record is gone. `isBeam` gets found=false and takes the task path, and the tracked skip in `writeVSCodeConfig` is the same for every slug.
- **Root group, then subdirectory group:** correct, but gated (finding 1).
- **`TestFabricVerbsRegenerateTheWorkspaceFiles`:**
  - Add plus regeneration records: correct. The first Add is the write, an unchanged hub records nothing, and a settings change and the raw worktree each record a write.
  - Unreadable settings: correct. The settings file step 1 wrote is removed and a directory planted. Regenerate fails with no entries, no lock and no file. Add of b-task records no write and warns. After Reconcile the folders are prime, Bolt, a-task, b-task.
  - Remove of the beam: correct. A write is recorded, the marked file is gone, and an unmarked operator file is kept.
  - Prune: correct. A dry run leaves the bytes alone; apply leaves prime, Bolt, b-task.
  - Anchor change: correct. `sub/.keep` is committed on b-task's branch, re-anchored, and `b-task/sub` is listed.
  - Failed remove: correct. `t.Setenv` in a subtest is fine with no parallel ancestor. The hub file then lists only prime and Bolt.
  - Checkout and rollback: correct. b-task's locked records sibling is left behind and not listed. The rollback branch is created from the current HEAD, as at base.
  - Clone-reset step: correct. `SetWorkspaceBuilder(nil)`, then `installWorkspaceBuilder`; LIFO cleanup restores the builder in order.
  - The clone check is gated behind every fabric step (finding 1).

**Findings**

1. **LOW, design.** `internal/ideengine/spawn_scenario_integration_test.go:391-474` and `internal/ideengine/workspacefile_integration_test.go:356-361`.
   - The `SubdirectoryAnchor` group builds its own hub, and the `--reset` clone check builds its own one-repository hub. Each depends on no state of the steps before it.
   - Yet each runs only when every earlier root-hub or fabric step passed (`if !t.Run(...) { return }`).
   - So one failed step there hides independent rules: the anchored seed and open, and the clone-reset counting.
   - The design decision "a failed step ends its flow" covers steps that build on each other, not separate hubs.
   - Evidence: spawn_scenario_integration_test.go:391,472-474,490; workspacefile_integration_test.go:357-361,368.
2. **LOW, consistency.** `internal/ideengine/spawn_scenario_integration_test.go:464` (step name "spawn skips a tracked .vscode on a task pair") and `internal/ideengine/spawn_clean_integration_test.go:151-155`.
   - By that step the shared pair was marked a beam by `checkBeamOpensBeamWorkspace`, and its origin record was removed by `checkBeamWithoutReadableOriginOpensBareFolder`.
   - It reaches the task path only because `isBeam` cannot find the record (spawn.go:118,138-144). It is no task pair as the name and doc state.
   - The comment "The skip, and no ignore rule, then keeps ... the exclude line out" is also wrong. The shared info/exclude already holds "/.vscode/" from the first clean step (gitexclude.go `resolveGitExcludePath` joins the common dir). `WithExcludeLines` deduplicates, so the exclude-unchanged assertion passes with or without the skip.
   - The settings.json absence check alone depends on the skip, now that `.vscode` is removed first. The base had the same shared-exclude state, so only the new comment's claim is new.
   - Evidence: spawn_clean_integration_test.go:153-154,190-193; excludelines.go:72-88; gitexclude.go `resolveGitExcludePath`.

**Tool calls**
1. spawn.go exclude and beam lines, and `fabricengine.List`: needed to judge the exclude and beam paths and the menu order, which the manifest lacked.
2. `ExcludeAnchoredDir`, `List` and `writeVSCodeConfig` bodies: needed to trace the exclude write and the tracked skip.
3. `mutateGitExclude`, `WithExcludeLines` and `AnchoredDirExclude`: needed to see whether a repeated line is written or deduplicated.
4. `resolveGitExcludePath` and hubforge exclude setup: needed to see whether the exclude is shared across worktrees.
5. Pair worktree creation grep and the base version of `checkTaskPairStaysClean`: needed to compare base and new preconditions of the exclude check.

I created no throwaway repository.
