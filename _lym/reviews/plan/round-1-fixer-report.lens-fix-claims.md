```yaml
lens: fix-claims
outcome: reported
```

fix-claims check of the change set: does every bound, guarantee or code fact the fix added hold at HEAD?

1. **MEDIUM.** Card 12's "On the host" records sync and "Confined git" paragraph: the records sync still runs unconfined git that reads the code index, so F2's premise is only partly resolved.
   - The card syncs records through a fabric opened with `UseHostRecords`, which sets no `host`, so `f.code` stays unconfined.
   - `Fabric.commit` (`internal/fabricengine/commit.go:88-106`) calls `readForeignProbes` whenever no merge record exists.
   - `readForeignProbes` (`mergestate.go:145-156`) runs `f.code.MergeHeadPresent()` and `f.code.ConflictedFiles()`, and the second reads the code worktree's index.
   - F2 cites D7's rule that every such child runs confined, "steps after the reset" included.
   - The card's sentence "Every git child of the plan that reads the worktree or its index" covers only the plan, so nothing confines or exempts this child.

2. **LOW.** Card 12, "Tent-writable files": "Module configuration and reed's record are read by the run's wiring".
   - Reed's record is also read by `PlanReset` itself, not only by wiring: `refuseReportHeadBatch` calls `gatefixer.StrandLive(deps.Reed, …)` for a recovery batch (`internal/websterengine/reset.go:361-362`).

3. **LOW.** Card 6, conclude check: "`commit-tree` makes a commit whether or not a merge is in progress, unlike `git commit`".
   - `git commit` also commits without a merge in progress when changes are staged.
   - The real difference is that it refuses when there is neither a `MERGE_HEAD` nor a staged change.

Claims I checked that hold:
- Adding a method to `websterengine.Git` breaks no other fake, since `weaverengine`'s `fakeGit`, `unreachableGit` and `mergeOnlyGit` embed the interface.
- lym's account setup links only `settings.json`, `plugins` and `CLAUDE.md`, so a no-follow transcript open does not trip on a linked `projects` directory on this host.

Extra tool calls:
- One grep for `websterengine.Git` implementers: my context showed only `realGit` and part of `fakeGit`.
- One grep and `ls -ld` for symlinked transcript directories: my context did not show how account `projects` directories are laid out.
- One read of the `fakeGit` and `mergeOnlyGit` struct declarations: my context did not show whether they embed `Git`.

I created no throwaway repositories and wrote no files.
