---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

### F1 — a NuGet package this machine lacks refuses the call (commit `33823bd01`)

- `internal/farmlisten/dependencies.go`: new exported sentinel `ErrPackagesLacking`, which `packageArchive` wraps.
  The message keeps the folder, the package names and the `dotnet restore` way forward. `moduleArchive` is unchanged.
- `internal/gatecli/farmattempt.go`: `runFarmAttempt` returns a refusal for that error and keeps the fallback for every other `Dependencies` error.
- `internal/gatecli/farmdotnet_integration_linux_test.go`: `APackageThisMachineLacksFailsTheRunNamingIt` wants the package and way forward,
  rejects "runs on this machine, not the farm", and wants no new run record.
  The commit carries `Loosened-Check` trailers for the assertions it dropped.
- `internal/gatecli/doc.go`, `docs/gate-farm.md`, the `runFarmAttempt` doc and `_lym/landing/summary.md` describe the refusal.

The facts the review left unverified:

- `output.Err` returns exit code 1 (`internal/output/output.go`), so the test's `gate` helper keeps wanting 1.
- `report` returns on a refusal before it writes any record (`internal/gatecli/run.go:916-917`).
- Red check: with the refusal branch removed,
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks/APackageThisMachineLacksFailsTheRunNamingIt` (tier1, `--host local`) ran and failed.
  The output held "runs on this machine, not the farm", and the hub held 2 run records where the test wanted 1.

The refusal applies to every farm-placed call, one placed by `auto` included.

### Self-check fixes (commit `89adfc4a1`)

- The refusal also says to pass `--host local` if a restore leaves it standing. `internal/gatecli/doc.go`, `docs/gate-farm.md` and the change description say so too.
- The doc of the test's `gate` closure says it returns the hub's latest run record.
- Red check: with the `--host local` clause removed, the same subtest ran and failed on the want "pass --host local to run the tier on this machine".

### Comment line breaks (commit `56f5cb8bc`)

A comment check flagged a wrapped break in the comments the F1 and self-check commits added, at `internal/gatecli/doc.go` and the `runFarmAttempt` doc.
Both are rewritten as one sentence per line, with no change in code.
`lym gate test --tier 0 ./internal/gatecli` after the rewrite: 701 passed, 0 failed, 51 skipped.

### Verification

Run before the F1 and self-check commits, all green:

- `lym gate test --tier 0 ./internal/gatecli ./internal/farmlisten`: 766 passed, 0 failed, 54 skipped.
- `lym gate test --host local --tier 1` over the farm, dependency and package tests of both packages (`-run 'Farm|Depend|Package'`): 145 passed, 0 failed, 0 skipped.
  `--host local` is needed because the farm has no `dotnet` on `PATH`, where the .NET test skips.
- `lym loom validate-description`: ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (the `gate` closure's doc is wrong for a refused call): fixed.
- fix-proposal, MEDIUM (`dotnet restore` cannot clear every refused package, and the refusal named no other way out): fixed.
  `worktreePackages` reads every `obj/project.assets.json`, one with no project file beside it included.
  The lens's second case, NuGet fallback package folders, was not run by the lens or by me; the same remedy covers it.
- fix-proposal, LOW (a bare `dotnet restore` at the worktree root may not restore every project): fixed by the same `--host local` way forward.
- fix-affected-set: no findings; no finding left unchecked.

## Disputed

## Deferred

## Rulings
