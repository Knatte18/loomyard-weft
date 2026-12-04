---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/dependencies.go:196
    summary: The new targets loop reads the dependencies of project-type libraries, where a project-to-project reference is written as a bare version, so the hub names its own projects as NuGet packages and the farm run is refused with ErrPackagesLacking, the lym-csharp proof run included.
    fix: "In worktreePackages' assetsFileName case in internal/farmlisten/dependencies.go, before the loop over assets.Targets, build a set of the lower-cased names of every assets.Libraries key whose library.Type is \"project\" (the part of the key before the \"/\", cut with strings.Cut). In the innermost loop, skip a dependency whose strings.ToLower(name) is in that set before calling minimumVersion. Keep reading the dependencies of project-type target libraries, since their package ranges are what a restore reads for a referenced project. In TestWorktreeDependencies (internal/farmlisten/dependencies_test.go), extend the assets fixture: add \"Other.Lib/1.0.0\":{\"type\":\"project\"} to libraries and \"Other.Lib\":\"1.0.0\" to the dependencies of the App.Lib/1.0.0 target entry, leaving the want list unchanged, so the row fails while a project name is sent."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/dependencies.go:196
    summary: The lowest versions of target ranges are also named for a project with a packages.lock.json beside it, whose restore takes the locked versions and may never have fetched those bounds, so a lock-file worktree that ran on the farm before can now be refused with a way forward that cannot clear it.
    fix: "In worktreePackages' assetsFileName case in internal/farmlisten/dependencies.go, run the loop over assets.Targets only when isRegularFile(filepath.Join(filepath.Dir(filepath.Dir(file)), packagesLockName)) is false, that is, when the project directory holding the obj directory has no lock file. Say so in the worktreePackages and WorktreeDependencies doc comments and in internal/farmlisten/doc.go, which already tie the read to a restore with no lock file. Unverified: that a NuGet restore from a valid lock file never fetches an eclipsed lower bound; this rests on the change description's own claim at _lym/landing/summary.md:24, not on a restore run."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/farmlisten/dependencies.go:196
    summary: The Goal's proof, a tier2 --host farm run on lym-csharp that restores offline and passes, was not made; the change description defers it without a recorded parent ruling, and F1 shows that run would have been refused.
    fix: "Leave the code in place and defer this finding to the run's parent, which chooses between two ways: have the tier2 --host farm run on lym-csharp made with the fixed binary once F1 is fixed, and its result put in the change description at _lym/landing/summary.md; or accept the proof as out of this change and file it as a board note for a new task."
---

### [BLOCKING] Project references are sent as NuGet packages

**Location:** `internal/farmlisten/dependencies.go:196`

**Issue:** The libraries loop keeps a project out through `library.Type == "package"`, but the new loop over `assets.Targets` reads every target library's `dependencies` with no such guard.
In a real assets file a project library's dependencies name the projects it references with a bare version:
`/home/knatte/Code/lym-csharp-LYMHUB/lym-csharp/dotnet/tests/LymCsharp.Regression.Tests/obj/project.assets.json:608-627` holds `"LymCsharp.Units": "1.0.0"`, `"LymCsharp.Hydraulics": "1.0.0"` and `"LymCsharp.Reporting": "1.0.0"` under `"type": "project"` entries.
`minimumVersion` accepts a bare version, so each of these is named as a package.
The farm's cache lacks it, so the farm lists it missing; this machine's global packages folder holds no `lymcsharp.*` directory either, so `packageArchive` fails with `ErrPackagesLacking` and `internal/gatecli/farmattempt.go:344` refuses the run.
A `dotnet restore`, the refusal's way forward, cannot clear it.
This refuses every farm run of a solution in which a referenced project references another project, the lym-csharp run the Goal asks for among them.
The test's `Project.Dep` row gives a project library a package-shaped range, so no row reaches this case; the code-tests lens's finding on that gap is folded into this one.

### [MEDIUM] Lock-file projects send lower bounds their restore never read

**Location:** `internal/farmlisten/dependencies.go:196`

**Issue:** The commit message, the doc comments and the change description all tie the new read to a restore with no lock file, and the change description says a restore from a valid lock file "reads no lower one".
The code still reads target ranges from the assets file of a project that has a `packages.lock.json` beside it.
A hub whose cache was filled by a lock-file restore can lack such a bound; the send then fails with `ErrPackagesLacking` for a package the farm's restore never needs, where the run went to the farm before this change.

### [MEDIUM] The Goal's farm proof run is not made

**Location:** `internal/farmlisten/dependencies.go:196`

**Issue:** The board entry's Goal ends: "Prove it with a tier2 `--host farm` run on lym-csharp that restores offline and passes."
`_lym/landing/summary.md:36-38` states the run is not part of this change, and the decision record carries no `Added after Discussion` entry that defers it.
Only the run's parent can rule on dropping a Goal point, and the code cannot settle it.
The run would also have caught F1.

## Rejected

- code-tests lens, missing test row for a project-to-project dependency: the same defect as F1; its test row is part of F1's fix.
- code-affected-set lens, BLOCKING and MEDIUM findings: duplicates of F1 and F2.
- Focus question on `minimumVersion` range forms: the code-correctness lens ran `[1.0.0, )`, `[1.0.0]`, `(, 2.0.0]`, a prerelease, a bare version, padded spaces and floating forms; each gives the right result, with no stray `]` or space.
- Focus question on the `Root-Cause:` trailer: it names the defect the diff removes, the read that left target dependency ranges out; the lock-file mismatch it touches is F2.
