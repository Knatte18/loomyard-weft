---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Round 2 fixer report

## Changes

- F1: `narrowTiersByDir` keeps a directory group's tiers whole when a .NET share selects more than one test project, and prints the reason.
  The kind is marked by a new `scopeKind.wholeAcrossProjects` field, set on the dotnet entry alone.
  The rule is stated in the doc comment, `internal/gateslot/template.yaml`, `internal/gatecli/doc.go` and `_lym/landing/summary.md`.
  The fixture held one test project, so the dotnet step of `TestGateTest_ScopeFlows` now commits a second one on the merge base.
- F1 red check: `TestGateTest_ScopeFlows` (tier1) failed with `wholeAcrossProjects: true` removed.
  It ran each project's selected class instead of `./...` and printed no shared-type line.
- F3: the keys are written in full on the comment and doc lines this branch added, beyond the five the review named.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, template clause placed before the `--diff` parenthetical: fixed.
- fix-consistency, LOW, short key names in `docs/overview.md` and `template.yaml`: fixed.
- fix-consistency, LOW, stale summary paragraph and "What changes" bullet: fixed.
- fix-proposal, MEDIUM, the `--diff` sentence read as covering the multi-project rule (`doc.go`, template): fixed.
- fix-proposal, LOW, summary lacked the `--diff` bound and held a stale paragraph: fixed.
- fix-affected-set, LOW, short key names left in `template.yaml` and `docs/overview.md`: fixed.
- fix-affected-set, LOW, stale summary paragraph: fixed.

## Disputed

## Deferred

## Rulings
