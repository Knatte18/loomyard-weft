---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1, commit `impactset: fix F1`.
  - `deriveTargetSet` in `internal/impactset/targets.go` returns `wholeTargets(resolvedBase, ...)` with a nil error when `embedAssetTestPackages` fails.
  - `eachGoFile` in `internal/impactset/assets.go` skips entries whose name starts with `_` or `.`.
  - The `DeriveChangedTargets` doc says an unreadable Go file widens the set to Whole.
  - No test added: the case never broke before and guards nothing critical, so test economy admits none. No test was red-checked.
  - The review's `fix` also asked for the sentence in the `embedAssetTestPackages` doc.
    I added it, then removed it after a fork pointed out it names another symbol, which the self-contained comment rule forbids.
- F2, commits `gate: fix F2` (two).
  - Embed-test exception added to the scope-own stderr line and its pinned literal in `internal/gatecore/scope_test.go`, `ScopeOwn` in `internal/gateslot/tiers.go`, the doc comments in `internal/gatecli/scope.go`, `internal/gateslot/template.yaml` and `docs/overview.md`.
  - The follow-up commit covers the sites the self-check found in the same set: the `NarrowDiffScope` line and its test literal, `OwnScope`, `internal/gatecli/scope.go` low-risk comment, the `--help` text in `internal/gatecli/cli.go`, the `Targets` doc, and the migration message in `internal/gateslot/reinterpret.go` with its test literals.
  - Left unchanged: `docs/research/run-time-savings-study.md:103`, a point-in-time study.
- Gate: `lym gate test --guards` over `./internal/impactset ./internal/gatecore ./internal/gateslot ./internal/gatecli` passed, and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness, LOW, doc comment of `embedAssetTestPackages` names `DeriveChangedTargets`: fixed (sentence removed).
- fix-code-correctness, LOW, F1 fallback has no test: disputed in effect, none added under the test-economy rule (the case never broke before).
- fix-code-consistency, LOW, `NarrowDiffScope` line and its test literal: fixed.
- fix-code-consistency, LOW, `internal/gatecli/scope.go` low-risk comment: fixed.
- fix-code-consistency, LOW, `OwnScope` field comment: fixed.
- fix-code-consistency, LOW, `--help` text in `cli.go`: fixed.
- fix-code-consistency, LOW, `Targets` doc and `derive.go:86`: `Targets` fixed; `derive.go:86` already says joined packages count as changed, left as is.
- fix-code-consistency, LOW, `reinterpret.go:125` and its test: fixed.
- fix-code-consistency, LOW, `docs/research/run-time-savings-study.md:103`: left, a measurement report.
- fix-proposal, LOW, three findings, the same sites as above: merged with them and fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
