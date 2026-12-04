```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced everything that reads the new dependency set outside the lines the diff touches. One BLOCKING finding and one MEDIUM finding.

**Per change, what reads it and whether the diff covers it**

1. **`worktreePackages` now also sends the lowest version of each dependency range in an assets file's targets** (`internal/farmlisten/dependencies.go:196-204`). This changes the output of `WorktreeDependencies`.
   - `internal/gatecli/farmchoice.go:227` `farmDependencies`: puts the list into the lease request and checks the frame size. Not updated; the larger list only matters for the frame cap. Covered.
   - `internal/farmserve/connection.go:338` `missingDependencies`: the farm reports each named version it lacks. `farmwire.HeldFiles`/`NuGetPackageDir` (`internal/farmwire/dependency.go:107-112, 215-225`) accept any id/version that fits the pattern, a project's name included. **Left wrong** (finding 1).
   - `internal/gatecli/farmattempt.go:344` turns `ErrPackagesLacking` into a gate refusal. **Reached by bad input** (findings 1 and 2).
   - `docs/gate-farm.md:134-140` describes the package set as what the lock or assets files name, plus the refusal and the `--host local` way out. Still accurate. Covered.
   - `internal/farmwire/runmessages.go:28`, `internal/gatecli/doc.go:533-538`, `internal/farmlisten/language.go:86` say "lock and assets files". Still accurate. Covered.
   - `internal/farmlisten/doc.go:61-62` was updated in the diff. Covered.
   - `internal/gatecli/farmdotnet_integration_linux_test.go:253-276` deletes the `obj` directories before checking what was sent (`:255-259`), so the new path never runs there. Its comment at `:102` already allows "a lower version it read while resolving". Not affected; no assertion went stale.
   - `TestWorktreeDependencies` (`internal/farmlisten/dependencies_test.go`) was updated in the diff. Covered, though its `Project.Dep` row bears on finding 1.
2. **`projectAssets.Targets`, a new decoded field.** Its only reader is `worktreePackages`. Covered.
3. **`minimumVersion`, a new unexported function.** Its only caller is `worktreePackages`. Covered.
4. **Repository rules.** `PATTERN-gate-farm`: dependencies still travel only through `farmlisten`. No PATTERN changes were declared, so nothing has to land. The commit has no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. Covered.

**Findings**

- **BLOCKING · design** · `internal/farmlisten/dependencies.go:196-204`
  The loop reads the dependencies of project-type target libraries, and a project reference appears there under its project name with a bare version. So the hub names its own projects as NuGet packages. Down the chain, the farm reports them missing (`internal/farmserve/connection.go:338`), the hub's global packages folder lacks them, and `packageArchive` fails with `ErrPackagesLacking`. `internal/gatecli/farmattempt.go:344` then refuses the farm run.
  - lym-csharp's own assets files show the pattern: `/home/knatte/Code/lym-csharp-LYMHUB/lym-csharp/dotnet/tests/LymCsharp.Regression.Tests/obj/project.assets.json:608-626` holds `"type": "project"` with `"dependencies": {"LymCsharp.Hydraulics": "1.0.0", "LymCsharp.Reporting": "1.0.0", "LymCsharp.Units": "1.0.0"}`.
  - So the proof run the Goal asks for (tier2 `--host farm` on lym-csharp) would be refused.
  - The old code filtered on `library.Type == "package"` (`dependencies.go:192`). The new loop has no such filter: it neither skips names that `assets.Libraries` lists as `project` nor reads only package-type target libraries.
  - The `Project.Dep` row in `dependencies_test.go:44` uses a package-shaped range, so no test reaches this.
  - Fix: skip a dependency whose name (case-insensitive) the same assets file lists as a `project` library.
- **MEDIUM · design** · `internal/farmlisten/dependencies.go:196-204`
  The lower bounds are also read from assets files of projects that have a `packages.lock.json` beside them. The change description says a restore from a valid lock file reads no lower version, so such a hub may never have fetched those bounds.
  - The farm lacks them, the hub lacks them, and `internal/gatecli/farmattempt.go:344` refuses a lock-file worktree that passed before.
  - The refusal's way forward, "run `dotnet restore`", cannot clear it, because a lock-file restore won't fetch the bound.
  - Fix: skip the target-range read for an assets file whose project directory holds a lock file.

Tool calls:
1. Grep for docs and fixtures that mention assets files: the manifest had none of them.
2. Read `docs/gate-farm.md:125-150`, the `gatecli/doc.go` and `runmessages.go` mentions, and farmkit: docs that describe the package set.
3. Grep for fixtures using `ProjectReference` and for the farm's `MissingDependencies`: to find the farm-side consumer and the fixtures.
4. Grep the .NET farm fixtures for `ProjectReference` and lock-file settings: to check whether the fixture reaches the new path.
5. Read `farmdotnet_integration_linux_test.go:30-80, 95-110, 245-275`: the fixture projects and the assertion on what was sent.

I created no throwaway repository.
