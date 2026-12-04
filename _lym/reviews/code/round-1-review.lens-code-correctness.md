```yaml
lens: code-correctness
outcome: reported
```

The code-correctness lens found one BLOCKING and one MEDIUM finding, both in the new loop over `targets`; `minimumVersion` parses correctly on every range form I ran.

**Cases run**
- `minimumVersion("4.5.5")` returns `4.5.5`. Correct.
- `minimumVersion("[2.0.0, 3.0.0)")`: the text after the `[` is cut at the comma to `2.0.0`. Correct.
- `minimumVersion("[4.0.0]")`: there is no comma, so the cut leaves `4.0.0]`; the `]` is trimmed to give `4.0.0`. Correct, with no stray `]`.
- `minimumVersion("[1.0.0, )")` returns `1.0.0`. Correct.
- `minimumVersion("(1.0.0, )")` and `minimumVersion("(, 2.0.0]")` both report false. Correct.
- `minimumVersion("[, 2.0.0]")`: the lower bound is empty, so it reports false. Correct.
- `minimumVersion("1.*")` and `minimumVersion("[1.0.*, )")` both report false. Correct.
- `minimumVersion("")` and `minimumVersion("   ")` both report false. Correct.
- `minimumVersion("[1.0.0-beta.2, )")` returns `1.0.0-beta.2`. Correct for a prerelease.
- `minimumVersion(" [ 1.0.0 , ) ")` returns `1.0.0`. Correct, with no stray space.
- The `targets` loop, with `Targets` nil or a library that has no `dependencies`, does nothing. Correct.
- The `targets` loop on a project-type target library, using the real lym-csharp assets file:
  - `"LymCsharp.Hydraulics/1.0.0": {"type":"project","dependencies":{"LymCsharp.Units":"1.0.0"}}` adds `LymCsharp.Units@1.0.0` as a NuGet package.
  - **Wrong**: that name is a project reference, not a package (finding 1).
- The `targets` loop on the assets file of a project with a `packages.lock.json` beside it adds every lower bound the ranges in `targets` admit.
  - **Wrong** whenever the hub's global packages folder lacks such a version (finding 2).
- Failure path, from a named dependency to the farm's missing list to `packageArchive`, then `lackingDependencies`, then `ErrPackagesLacking`.
  - It runs as written, but its way forward, `dotnet restore`, cannot clear findings 1 and 2. That is folded into those findings.

**Findings**

1. **BLOCKING, design** — `internal/farmlisten/dependencies.go:196-204`
   - **Summary:** The new loop reads the dependencies of project-type target libraries. A project-to-project reference appears there as a bare version (`"LymCsharp.Units": "1.0.0"`), so `minimumVersion` names it and it is sent as a NuGet package.
   - **What follows:**
     - No feed or global packages folder holds a project, so the farm lists it as missing (`internal/farmserve/connection.go:338`).
     - The hub's `packageArchive` then finds it lacking and refuses the farm run with `ErrPackagesLacking` (`dependencies.go:376-379`, `internal/gatecli/farmattempt.go:344`).
     - A restore cannot clear that refusal.
   - **Scope of the break:**
     - It refuses every farm run of a solution where a referenced project itself references another project.
     - That includes the tier2 `--host farm` run on lym-csharp that the Goal asks for.
     - The old libraries loop excluded projects by checking `library.Type == "package"`; the new loop has no such check.
   - **Evidence:**
     - `/home/knatte/Code/lym-csharp-LYMHUB/lym-csharp/dotnet/tests/LymCsharp.Regression.Tests/obj/project.assets.json:608-627` holds project libraries whose dependencies are `LymCsharp.Units`, `LymCsharp.Hydraulics` and `LymCsharp.Reporting`, each at `1.0.0`.
     - `~/.nuget/packages` holds no `lymcsharp.*` directory.
   - **Fix:** Skip any dependency name that the same assets file's `libraries` list with type `project`, compared case-insensitively.
   - **Test:** The test's `Project.Dep` row gives a project library a package range, so it never covers this case. It needs a row where a project library depends on another project library.

2. **MEDIUM, design** — `internal/farmlisten/dependencies.go:196-204`
   - **Summary:** Lower bounds from `targets` are named even for a project whose `packages.lock.json` sits beside it.
   - **Why it is wrong:**
     - `_lym/landing/summary.md:24` says a restore with a valid lock file "takes the locked versions and reads no lower one".
     - So the hub's global packages folder may never have fetched those versions, for example on a fresh cache restored from the lock file.
     - The farm restore does not need them, yet the send refuses with `ErrPackagesLacking`. Before this change the same run worked, and its way forward, `dotnet restore`, would not fetch them.
   - **Fix:** Read the dependency ranges in `targets` only when no lock file sits beside the project, that is, `packages.lock.json` absent from the parent of the `obj` directory.

Tool calls:
- grep for `MissingDependencies` in `internal/farmserve` and `internal/farmwire`, plus a listing of `~/.nuget/packages` for `lymcsharp`. The manifest did not show how the farm decides what is missing, nor whether the hub's cache holds project names.

I created no throwaway repositories.
