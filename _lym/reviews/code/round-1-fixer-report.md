---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1 (commit 955a65ab9): `internal/shuttleparity/seats.go` `measureCallStandIn` doc line now reads "It is the call a hub gives its darn-write key when that key's tiers take no targets."; the value is unchanged.
- F2 (commit e2595131e): `internal/darnengine/spec_test.go` lost the `noTierDescription` constant and its use in the no-tier row's `wantInPrompt`; the const block comment now names one line.
  Red-checked `TestDarnSpec/a_hub_with_no_test_tier_tells_the_gated_writer_no_test_run_exists,_and_names_no_measuring_call` through `lym gate test ./internal/darnengine -- -run 'TestDarnSpec$'`:
  with the stencil's no-tier sentence broken it failed with `lead prompt does not contain "This hub declares no test tier..."`.
  The stencil was restored and `git diff` showed only the intended edits; the gate on `./internal/darnengine ./internal/shuttleparity` then passed.
- `lym loom lint-comments` reported ok before the commits.

## Self-check

All four forks returned reports.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
