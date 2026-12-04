```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the F1/F2 change set (commit bba64066c plus the summary.md edit).

1. **LOW**: `internal/farmlisten/dependencies.go`, the `projectAssets.Targets` field comment (just above `Targets`).
   - It still says each library carries "the version range of each package it depends on".
   - The fix's own new comment says `Dependencies` also holds referenced projects, written as a bare version like a package ("A dependency on a referenced project is written as a bare version, like one on a package"), and the loop now skips them.
   - The sibling field comment is therefore stale: the map holds ranges for packages and for referenced projects.

2. **LOW**: `internal/farmlisten/dependencies.go`, the `WorktreeDependencies` doc comment: "An assets file of a project with no lock file beside it also names the lowest version each of its dependencies admits."
   - The rewording dropped "package" (it was "each package dependency it records admits").
   - "its dependencies" now includes dependencies on referenced projects, which the code names nothing for (`referenced[...]` → `continue`).
   - `doc.go` ("each package dependency of an assets file") and the `worktreePackages` comment ("each package range of its targets") both keep the qualifier.

I found no other disagreement. `docs/gate-farm.md:135`, `internal/farmwire/runmessages.go:28` and `internal/gatecli/doc.go:533` describe the read only as "lock and assets files", which still holds. The edited change description agrees with the code.

Tool calls (1 of 6):
- `git grep` for "lowest version", "lower bound" and "assets file(s)" outside `internal/farmlisten`: my context lacked any search for twin descriptions elsewhere in the repository.

I created no throwaway repositories.
