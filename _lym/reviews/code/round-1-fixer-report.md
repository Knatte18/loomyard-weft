---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1: `dotnetTargetFramework` in `cmd/lym/csharpfixtures_integration_test.go` now calls `t.Fatalf` when `dotnet --version` fails, and its doc comment says so.
  The caller's `exec.LookPath` skip stays. `summary.md` gained a Changes bullet for it.
  Commits `24f82f0bd` (F1, F3) and a follow-up for the test's own doc comment, which a self-check fork found stale.
- F2: `checkCleanedUp`'s doc comment in `internal/farmserve/runsession_integration_linux_test.go` now says each directory is empty but the home, which holds only the toolchains' home directories.
  The proposed wording wrapped at a fixed column, so I split it into three sentences. Marked fixed as proposed in substance.
  Commit `139a930eb`.
- F3: the `summary.md` bullet now says the gate package's .NET fixture tests skip only when `dotnet` is missing from PATH, which each test checks before it calls `requireDotnetTestPackages`.
  `lym loom validate-description` reports ok. `summary.md` lies under `_lym`, so it is in no commit.
- F4: the `os.RemoveAll` of `home/.dotnet` is gone from the `EmptiedRun` row in `internal/farmserve/ramroot_test.go`. Commit `2b8550671`.
  The `summary.md` Tests sentence for that row now reads "an emptied run directory" (found by a self-check fork).
- Red-check of `TestRunDirectory_HomeHoldsTheDotnetSharedMemoryDirectory` (tier 0): with the `languageHomeDirs()` loop in `makeWorkDirs` cut to `[:0]`, both `NewRun` and `EmptiedRun` failed.
  The loop was restored, and `git diff` was empty.
  With the fix applied, the test passes.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the compile test's own doc comment still said it skips with no SDK. Fixed.
- fix-proposal, LOW: the `summary.md` Tests sentence said the emptied home "had lost it", which F4 made untrue. Fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
