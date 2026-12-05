---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: cmd/lym/csharpfixtures_integration_test.go:125
    summary: dotnetTargetFramework still skips TestCSharpFixtures_CompileWithDotnet when a dotnet on PATH runs and errors, so the Goal's rule that a skip covers only a missing program is left unbuilt there
    fix: "In cmd/lym/csharpfixtures_integration_test.go, change the t.Skipf in dotnetTargetFramework (line 125) to t.Fatalf, with the message \"dotnet --version failed, so no .NET SDK runs: %v\\n%s\". Replace its doc comment's third line (line 120) with \"It fails the test when `dotnet --version` fails: a skip covers only a missing program, which the caller checks for.\" The caller's exec.LookPath skip at lines 59-62 stays. Add the change to the Changes section of _lym/landing/summary.md."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/runsession_integration_linux_test.go:108
    summary: checkCleanedUp's doc comment still says the run directory holds only empty directories, while its body now accepts a home that holds the toolchains' home directories
    fix: "Change the first doc-comment line of checkCleanedUp (line 108) to \"// checkCleanedUp checks that the run directory holds only the directories a run works in, each empty but the home, which holds only the toolchains' home directories,\" and keep line 109 as it is."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Changes section says requireDotnetTestPackages now skips only when dotnet is missing from PATH, but the function no longer skips at all; its callers' exec.LookPath check is the only skip
    fix: "In _lym/landing/summary.md, replace the bullet's first line \"`requireDotnetTestPackages` in the gate package's .NET fixture tests now skips only when `dotnet` is missing from PATH, and its callers check that.\" with \"The gate package's .NET fixture tests now skip only when `dotnet` is missing from PATH, which each test checks before it calls `requireDotnetTestPackages`.\""
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/farmserve/ramroot_test.go:150
    summary: The EmptiedRun row removes home/.dotnet before run.empty(), which removes every entry of the run directory itself, so the step suggests a precondition the row does not need
    fix: "Delete the line mustDo(t, os.RemoveAll(filepath.Join(run.path, \"home\", \".dotnet\"))) from the EmptiedRun row of TestRunDirectory_HomeHoldsTheDotnetSharedMemoryDirectory. Unverified: that the row still fails once makeWorkDirs stops creating the home directories; it does, since empty removes the home before makeWorkDirs runs (ramroot.go:181-190)."
---

### [MEDIUM] A dotnet that runs and errors still skips the C# fixture compile test

**Location:** `cmd/lym/csharpfixtures_integration_test.go:125`
**Issue:** The Goal asks that a skip cover only a missing program and that a program that runs and errors fail the test.
The diff makes that change in the gate package's .NET probe, but `dotnetTargetFramework` in `cmd/lym` keeps the same `t.Skipf("dotnet --version failed, so no .NET SDK is installed: ...")`, and its doc comment at line 120 says it skips.
Its caller `TestCSharpFixtures_CompileWithDotnet` already skips on a missing `dotnet` at lines 59-62, so this second skip hides an erroring program exactly as the Goal's failing run did.

### [LOW] checkCleanedUp's doc comment says every work directory is empty

**Location:** `internal/farmserve/runsession_integration_linux_test.go:108`
**Issue:** The comment says the run directory "holds only the empty directories a run works in".
After the diff the home branch at lines 118-121 accepts the toolchains' home directories, so the comment contradicts the check it documents.

### [LOW] The change description says requireDotnetTestPackages skips

**Location:** `_lym/landing/summary.md`
**Issue:** The diff turns every `t.Skipf` in `requireDotnetTestPackages` into `t.Fatalf`; the only skip left is each caller's `exec.LookPath("dotnet")` check (`dotnetfixture_integration_test.go:46-49`, `farmdotnet_integration_linux_test.go:173-176`, `redfirstdotnet_integration_test.go:39-42`).
The summary's bullet says the function itself "now skips only when `dotnet` is missing from PATH", which the diff does not bear out.

### [NIT] The EmptiedRun row removes a directory empty removes anyway

**Location:** `internal/farmserve/ramroot_test.go:150`
**Issue:** `runDir.empty` removes every entry of the run directory before it calls `makeWorkDirs` (`ramroot.go:177-191`), so removing `home/.dotnet` first changes nothing the row observes.
The line reads as a precondition the row depends on, which misleads a reader about what the row tests.

## Focus answers

- Run-home creation: `makeWorkDirs` runs from both `newRun` and `empty`, creates each level with `MkdirAll` at 0700, removes and rewrites nothing, and returns its error to both callers; `newRun` removes a half-built run directory on failure. Not a defect.
- Shared-memory path: `dotnetSharedMemoryDir` is the parent of the `.../shm/session0` path whose `mkdirat` failed in the Goal, and the runner neither changes user nor sets `XDG_RUNTIME_DIR`, so the run's `dotnet` owns the 0700 directory. Not a defect.
- Skip narrowing in the gate package: every probe failure in `requireDotnetTestPackages` now fails the test, and the callers skip only on `exec.LookPath`. Not a defect; the same rule is left unbuilt in `cmd/lym`, which F1 records.
- Scope: the `golang.go` method is forced by the interface the fix extends, and the `doc.go` paragraph documents the toolchain kind's new duty. Both trace to the home fix; no change lies beyond the Goal.
- Test economy: `TestRunDirectory_HomeHoldsTheDotnetSharedMemoryDirectory` pins presence and mode at tier0 from a literal path; the `checkCleanedUp` change is forced, since the home is no longer empty after `empty`, and pins that no earlier run's file is left in it. They do not duplicate each other.
- Root-Cause trailer on 914e8927a: it names the missing shared-memory directory and the race it causes, which is the defect `makeWorkDirs` now removes. Not a defect.

## Rejected

- code-tests' finding that `checkHomeHoldsOnlyToolchainDirs` takes its expected set from `languageHomeDirs`: the helper checks that a cleaned-up home holds nothing a run left, for every language's directories; the tier0 test already pins the .NET path from a literal, so the helper is no tautological test of that path.
- code-affected-set's NIT on `newRunDirectory` in `runner_integration_linux_test.go`: that fixture lives in the external test package, cannot call `makeWorkDirs`, and serves runner tests that start no `dotnet`, so its home needs no shared-memory directory.
