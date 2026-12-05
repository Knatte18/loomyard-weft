```yaml
lens: code-affected-set
outcome: reported
```

Task: review the affected-set lens. For each change the diff makes, find what calls, reads, asserts or describes it, and report what the diff leaves wrong.

**Per change, the set found, covered or not**

1. **`serverToolchain.homeDirs` added to the interface** (`internal/farmserve/language.go:23-25`)
   - Implementers: `dotnetSDKToolchain` (`dotnet.go:32`) and `goEnvToolchain` (`golang.go:26`). Both are covered.
   - No other implementer or fake exists under `internal/`.
   - The `serverToolchains` registry (`language.go:34-37`) has both kinds. PATTERN-language-table's rule that every registry covers each of its kinds holds.

2. **`languageHomeDirs`** (`language.go:198-205`)
   - Callers: `makeWorkDirs` (`ramroot.go:168`) and `checkHomeHoldsOnlyToolchainDirs` (`runsession_integration_linux_test.go:196`). Both are covered.
   - Production code reaches it, so PATTERN-test-only-code holds.

3. **A run's home now holds the toolchain directories after `newRun` or `empty`** (`ramroot.go:160-174`)
   - `doc.go:150-151` is updated. Covered.
   - `checkCleanedUp`'s body is updated to accept the home's contents (`runsession_integration_linux_test.go:118-121`), and its six call sites (lines 351, 407, 427, 454, 467, 500) go through it. Covered.
   - `checkCleanedUp`'s doc comment (`runsession_integration_linux_test.go:108`) still says the run directory "holds only the empty directories a run works in". Not covered: see finding F1.
   - `newRunDirectory` in `runner_integration_linux_test.go:47-59` builds a run directory by hand without the home directories. Not covered: see finding F2.
   - `doc.go:78`, `doc.go:232-233` and `pattern/PATTERN-gate-farm.md` say nothing about what a home holds. They stay correct.

4. **`dotnetSharedMemoryDir` constant** (`dotnet.go:22-25`)
   - Its one reader is `homeDirs`. Covered.
   - `ramroot_test.go:160` spells the path as a literal on purpose, as the independent expected value. That is not a PATTERN-code-conventions violation.

5. **The .NET probe now fails instead of skipping** (`dotnetfixture_integration_test.go:171-213`)
   - Callers: `writeDotnetFixture` → `TestGateTest_DotnetFixture`, which still skips only on `LookPath` (line 46-48). Covered.
   - `dotnetFixtureFiles` → `TestGateRedFirst_Dotnet`, which skips only on `LookPath` (`redfirstdotnet_integration_test.go:39-42`). Covered.
   - `newDotnetFarmRig` (`farmdotnet_integration_linux_test.go:170-177`): its doc comment says it skips only when dotnet is not on PATH, which stays true. Covered.
   - The parse checks inside the helper (lines 181-183 and 192-194) were already `Fatalf`, so the helper has no `Skip` left (`grep` shows only line 48). Covered.
   - The doc comments of every function in the chain (lines 33-34, 88, 106, 174-175, and `redfirstdotnet_integration_test.go:26`) are updated. Covered.

6. **Commit messages**
   - `914e8927a` carries `Root-Cause:`. No `Pattern-Departure:` or `Loosened-Check:` trailer appears in the range.
   - The `Skipf` → `Fatalf` changes tighten checks rather than loosen them, so no `Loosened-Check` trailer is needed.
   - The diff touches no stencil and declares no PATTERN change, so "Declared PATTERN changes landed" raises nothing.

**Findings**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `internal/farmserve/runsession_integration_linux_test.go:108`
  - Summary: `checkCleanedUp`'s doc comment still says the run directory "holds only the empty directories a run works in". After the diff its body accepts a home that holds the toolchain directories, so the comment contradicts the check.
  - Evidence: line 108 against lines 118-121 and 190-191 in the same file.

- **F2**
  - Severity: NIT
  - Class: consistency
  - Location: `internal/farmserve/runner_integration_linux_test.go:47-59`
  - Summary: the `newRunDirectory` fixture copies `makeWorkDirs`'s directory list but not the home directories `makeWorkDirs` now adds. Runner tests therefore run in a home that production never gives a run.
  - Evidence: `runner_integration_linux_test.go:51-57` against `ramroot.go:168-172`.

I created no throwaway repository.

Tool calls:
1. Searched for other `serverToolchain` implementers, the remaining skip wording in the gatecli tests, `newRunDirectory` and docs on the run home. My context held none of these.
2. Grepped `doc.go`, the gate-farm background and `runsession.go` for text about the home. My context had no doc text on the home's contents.
3. Grepped `doc.go` and the gate-farm background for text about the run directory and its emptying, to check the layout docs. Same gap.
4. Grepped the .NET test files for skip claims. My context had only the hunks' doc comments.
5. Read every `Skip` call and the body of `requireDotnetTestPackages` (lines 176-200). The diff's context lines left out the parse-failure branches.
