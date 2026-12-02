---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1 (commit 3c899dbd8): `RowName` is now set at the three spawn sites.
  - `internal/landingshed/prsession.go` `sessionSpec` sets `RowName: p.name`.
  - `mergeresolve.Deps` gained `RowName`, and `buildConflictSpec` copies it into the spec.
    `landingshed.newResolver` takes a row-name argument: `finalizeName` from Finalize, `parentAlignName` from Parent-Align, and the producer name from `MergeParent`, which `entries_dependencyawait.go:83` calls with `row.Name`.
  - `frictionengine.Deps` gained `RowName`, and `buildReflectionSpec` copies it into the spec.
    `loomcli`'s `reflectFriction` sets it to `loomshed.NameFrictionReflect`, and `run.go` gained the `loomshed` import.
  - The change description's row-name list names the three sessions.
    The row calling `MergeParent` is Dependency-Await, not the Parent-Merge row the review's fix text unverifiedly assumed, so the bullet names Dependency-Await.
    `lym loom validate-description` passes.
- F2 (same commit): the commit message carries the `Root-Cause:` trailer the review gave.
- F3 (commit 78aa16d30): `statusline_test.go` is deleted.
  `TestPrepare_ExportsTheResolvedAccount` gained the row `ARowNameIsTheStatusLineKindAheadOfTheRole`, with `RowName: "Darn-Write"` and `Role: "darn"`.
  It asserts the status line command carries `--kind 'Darn-Write'`.
  The table gained `rowName`, `role` and `wantKind` fields, and `wantKind` defaults to `session`.
  Red-check: with `sessionKind`'s row-name case disabled, `lym gate test --tier 0 ./internal/shuttleengine/claudeengine -- -run TestPrepare_ExportsTheResolvedAccount` ran and failed on that row, with the status line recording `--kind 'darn'`.
  The break is restored, and `git diff` is empty.
- Gate: `lym gate test --tier 0` over `claudeengine`, `landingshed`, `mergeresolve`, `frictionengine` and `loomcli` passed with 0 failures.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, MEDIUM: the summary bullet named a Parent-Merge row that no code registers.
  Fixed: the bullet names Dependency-Await.
- fix-proposal, LOW: Finalize and Parent-Align pass name constants, not a row's own name.
  Disputed, premise false: `finalizeName` is "Finalize", the registry key at `internal/shedrecipe/registry.go:32` and `loomshed.NameFinalize`.
  `parentAlignName` is "Parent-Align", equal to `loomshed.NameParentAlign` (`internal/loomshed/loomshed.go:29`).
  The same constants key each row's `RowEntry` and gate calls.
- fix-affected-set: no findings.

## Disputed

- The fix-proposal LOW above, ground `premise false`, evidence `internal/shedrecipe/registry.go:32`, `internal/loomshed/loomshed.go:29`, `internal/landingshed/finalize.go:47`, `internal/landingshed/parentalign.go:20`.

## Deferred

Nothing deferred.

## Rulings

No ruling reached me.
