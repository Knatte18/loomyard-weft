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
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1.** `impactset.DependentsAcrossModules` builds one graph of the worktree's modules, and `importersOf` uses it.
  It also lists each module `own` names and the modules nested in each, so a hub whose Go module sits in a subdirectory keeps its listing.
  `cardDependents` and `DependentPackages` are unchanged.
  `TestImportersOf_NamesThePackagesWhoseBuildOrTestsImportTheChange` gained a nested module with a root importer.
  Red-checked at tier1 by joining no module directory onto a seed: the test failed, with `./usesdep` missing from the importers and the stderr line.
- **F2.** `redFirstCall.run` runs each package group in the module that holds it,
  and `changedTestsAt` names a nested module's tests by that module's import path.
  The nested modules are read from the Go module's directory, which is the worktree root in the finding's case.
  The finding's unverified facts: a root run of a `lymnet` package fails with
  `main module (github.com/Knatte18/loomyard) does not contain package ...`, seen in a `lym gate test` run here.
  The overlay keys are absolute paths (`baseOverlay`), so it is unchanged; no end-to-end red-first run of a nested test was made.
  Red-checked at tier0:
  `TestChangedTestsAt_ComparesTheTestFilesOfEachPackageHoldingAChangedOne` failed with `example.com/m/nested/d` for `example.com/n/d`
  when every directory was given to the root module.
  `TestRedFirstCallRun_JudgesTheTierRunsOfTheChangedTestsOnTheBase/ATestOfANestedModuleRunsInThatModule` failed on the run directory
  when the run stayed in the root module.
- **F3.** Removed the `//lym:guard` line.
- **F4.** Removed the task name at the three sites and renamed the constant to `networkNoCaller`.
- **F5.** The plan spec names `tiercheck.Require` for the network module.
- **F6.** Both pattern sentences name the network module's kit.
- **F7.** The overview lists `netdirs/` and `spawn/`.

Self-check changes: `importersOf` returns early when the change names no package, and comments in `stepsdoc.go`, `redfirst.go`
and `testonlycode_linux_test.go` now agree with the fix.
The early return has no test of its own.

## Verification

- `lym gate test --guards` and `lym gate test --tier 1` over `./cmd/lym`, `./internal/gatecli` and `./internal/impactset` passed after the last edit.
  The tier1 run skipped `TestNextestJUnitContract`, since `cargo` is not on PATH.
  `./internal/testkit` passed its tier1 run before the self-check, and was not edited since.
- `lymnet/testkit/testmain` was **not run**: `lym gate test ./lymnet/testkit/testmain` ran it from the root module and failed setup with the error above.
  `go vet -tags tier0 ./testkit/testmain` in `lymnet` passed; the only edit there removes a comment line.

## Self-check

- fix-code-correctness, LOW, an empty `own` spawned `go list` over every module: fixed.
- fix-code-consistency, MEDIUM, `stepsdoc.go` still bounded importers to one module: fixed.
- fix-code-consistency, MEDIUM, the allowlist comment required a part's slug: fixed.
- fix-code-consistency, LOW, `redfirst.go` field comments: fixed.
- fix-code-consistency, LOW, comments naming `tiergate.Require` alone: disputed, premise false.
  `internal/gatecli/doc.go:149`, `internal/gatecli/stepsdoc.go:48` and `:64` and `internal/impactset/doc.go:59`
  each name `tiercheck.Require` in the following sentence.
- fix-proposal, MEDIUM, the allowlist comment: fixed, the same as the consistency finding.
- fix-proposal, LOW, the empty `own` listing: fixed, the same as the correctness finding.

## Disputed

## Deferred

## Rulings
