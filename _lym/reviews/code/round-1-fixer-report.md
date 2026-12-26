---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Code review round 1 — fixer report

## Changes

- **F1** (`a3a23dc4b`, header in `889e86310`):
  - The verdict assertions left `TestNewDarn_Routing`, which keeps its edge and entry gate assertions.
  - `DarnDepsBranchWork` in `internal/loomcli/historyfamily_pairhub_test.go` now runs the row over `taskChangedPaths` on the pair hub.
    It asserts the halt, then commits the removal and asserts Done.
  - The test made `internal/loomcli` hold 224 fixture builder call sites over its cap of 222, so `builderCallCap` is now 224.
    The commit carries a `Loosened-Check` trailer for it.
  - The two facts the review left unverified:
    - Red check: with `taskChangedPaths` broken to compare the base with itself,
      `TestHistoryFamily_OverAPairHub` ran at tier1 and failed in `DarnDepsBranchWork`
      with `"done", halt false` where it wants Stuck with a halt. It passed with the reader restored.
      The assertion that the reason leaves out the parent's file was not broken separately.
    - Budget: the fixture builder cap was the one limit the guard run reported.
- **F2** (`0e9cf0dc9`): the `evaluation` profile sets `report_dir: ""`, with its test row and the package doc.
  - Red check: with `report_dir` removed from the template, `TestTemplateDarnOnlyProfiles/evaluation` failed
    on the settings map lacking it.
- **Change description** (`_lym/landing/summary.md`): the Tests, To check by hand and What changes sections now match both fixes.
  `lym loom validate-description` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the header of `historyfamily_pairhub_test.go` left out the changed paths: fixed.
- fix-proposal, MEDIUM, the change description was made stale by F1: fixed.
- fix-proposal, LOW, the change description left out the emptied `darn.report_dir`: fixed.

The consistency lens also noted, outside its own scope, that the `docs` profile is described as writing no report
but leaves `darn.report_dir` to the hub.
It predates this change and no finding covers it, so it is unchanged.

## Disputed

## Deferred

## Handed to the parent

## Rulings
