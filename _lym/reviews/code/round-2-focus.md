---
round: 2
focus:
  - "internal/farmlisten/dependencies.go, the read of assets.Targets in worktreePackages: in a real project.assets.json a library of type \"project\" lists the projects it references among its target dependencies with a bare version. Settle whether any referenced project can still be named as a NuGet package, including through a difference in letter case, and whether the package ranges listed under a referenced project are still read."
  - "internal/farmlisten/dependencies.go, worktreePackages: settle which lower bounds of target dependency ranges are named for a project with a packages.lock.json in the directory holding its obj directory, and for one without, and whether each matches what that project's restore reads. Check that the worktreePackages and WorktreeDependencies doc comments, internal/farmlisten/doc.go and _lym/landing/summary.md say what the code does."
  - "internal/farmlisten/dependencies_test.go, TestWorktreeDependencies: settle whether a break that names a referenced project as a package, or that mishandles the target ranges of a project with a lock file, would be caught."
  - "_lym/landing/summary.md and the commit messages of the range: the board entry's Goal asks for a tier2 --host farm run on lym-csharp that restores offline and passes. Settle what these texts claim about that run, and whether the diff and the record bear the claim out."
---
