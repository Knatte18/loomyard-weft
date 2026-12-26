```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check that the code the fix changed is correct (lens fix-code-correctness).

**LOW**: `ensurePackages` / `ownBuildsLackingPackages` (`internal/gatecli/redfirstcheckout.go`), F2. A tier that will run nothing now has its own build run, and that build can fail the whole check.
- Input: two TypeScript tiers in `a` and `b`, each with its own build. Only `a/node_modules` exists, and the diff changes only a test file under `a/`.
- Before the fix, the early return ran no build. Tier `b` was skipped as "the dir b of tier1 holds none of them", and `a` judged the diff.
- Now `ownBuildsLackingPackages` does not look at `language.targets(tier, …)`, so `b`'s build runs. If it fails or times out, the call exits 1 before `a` runs.
- The new row `ATiersOwnBuildRunsWhenOnlyAnotherTiersDirHoldsPackages` asserts this case. Its changed file is under `web`, and the second tier's dir `api` holds none of the changed files, yet `exit 4` there fails the check.
- The review's `fix` text asks for exactly this, and the path where no directory holds packages already builds for such tiers.

I found no other correctness defect:
- All callers of `OwnPackageTiers`, `vetStepRun`, `ensurePackages` and `buildWayForward` match the new signatures.
- `CheckDirs` gets `(l.WorktreePath(), baseDirOf(l))` from its one caller, `internal/configcli/hubwide.go`, so its `filepath.Rel` result fills unset dirs as the run-time `WithDefaultDir(location.AnchorRel)` does, assuming `baseDirOf` returns the anchor dir (I did not read it).
- The `derived.tiers` assertion in the new F3 test can detect a wrong `keptTiers` in the non-Go kinds too, because `diffScopeByDir` always returns a per-tier map.

Tool calls (3 of 6), no throwaway repositories:
1. Grep over `dotnetscope.go`, `rustscope.go`, `importscope.go` and `CheckDirs` callers: my context lacked the non-Go derivations and the config write path.
2. Read `hubwide.go`, the `WithDefaultDir` callers, and the rust and dotnet scope code: needed to see the anchor argument and whether those kinds return per-tier maps.
3. Grep for the `configDirs` fields: my context lacked what `dirs.root` and `dirs.worktree` hold.
