---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

F1, commits `60c2582bd` and the self-check follow-up:

- `internal/gatecli/cardtiers.go`: new constant `editedTier = 1`.
  `withEditedTiers` now runs tier1 alone, when it is declared, not manual, not listed or covered, and narrowable.
  The covered-package pass and the per-tier map are gone, and the file header and doc comment name tier1.
- `scope.go` (`editedTiers` field, `computeScope` doc, `listedPackages` comments), `tiers.go` and `doc.go`'s `# Edited tiers` section name tier1.
- `contracts/specs/loom-plan-spec.md`, Per card bullet: both lines reworded as the review proposed.
- `cardtiers_test.go`, `TestWithEditedTiers`:
  - tier1 `Require` file row now also checks scope order across modules and the stderr line;
  - tag row uses `taggedFile(1)`;
  - two-tier row names tier1 and tier6 and wants tier1 alone;
  - the two covers rows became one row, `a higher non-manual targetable tier adds nothing`;
  - the listed-tier row now covers tier1 under a listed tier2;
  - the `{args}` row runs under a config variant whose tier1 command holds no `{args}`;
  - tier4 and tier5 left the shared config, since no row reaches them.
- `_lym/landing/summary.md`: title, opening, `Which tier`, `A package's tiers` and `Tests` match; `Covered packages` removed.
  `lym loom validate-description` passes.

Red-check: broke the selection to `len(packageTestTiers(...)) > 0`; `TestWithEditedTiers` failed in the tier0 gate on the `a higher non-manual targetable tier adds nothing` and `a tier0 test file, a file that is no test...` rows.
Restored; `go vet ./internal/gatecli` is clean.

Gates: tier0 `TestWithEditedTiers|TestPlanTierRuns` passed; tier1 `./internal/gatecli` passed (1202 passed, 0 failed, 3 skipped).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW, stale plural wording in `tiers.go`, `scope.go`: fixed.
- fix-proposal, LOW, spec line reads awkwardly without a comma: left as the review wrote it; the sentence parses.
- fix-affected-set, LOW, plural wording in `scope.go`: fixed, same change as above.

## Disputed

None.

## Deferred

None.

## Rulings

None.
