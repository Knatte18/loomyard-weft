---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

Commit `1e7bd2b0e` (F1 and F3, which share `contracts/stencils/stencils.go`):

- F1: every writer's prompt now holds `darn-fragment-measurements`.
  `mayAskForMeasurements`, `gateLabel`, `changeTypes`, the `measurements` marker and its parameter are gone.
  The stencil comments, `darn-template-write`, the `DarnTable` and `darnengine` package docs and both research texts say so.
  In `TestDarnSpec`, the three rows on when the rule stays are deleted, and the change-types row now requires the rule.
  `labelled` no longer adds the `trial` type, which only a deleted row used.
  Red check: with `measurementsStencil` taken out of the list in `makeChangeList`,
  the change-types row failed with `lead prompt does not contain "Run them in this session: no subagent runs them."`.
- F3: the `LoomFragmentLoosenedCheck` doc states the darn writer's exception, and the test-economy fragment's comment names how that prompt gets it.
  The `LoomFragmentTestEconomy` doc, the Go twin of that comment, no longer says a brief includes it "by name".

Commit `a23449215`:

- F2: the `langtable` package doc and `pattern/PATTERN-language-table.md` name the empty-invocation fact.

Change description (`_lym/landing/summary.md`, from the self-check):
it now says two passages are left out and that every writer keeps the measurement rule,
and it drops the line saying no test was run.
The "After" counts of the Go change and the bug are raised by 429, the `wc -w` count of the fragment's body.
`lym loom validate-description` passes.

`lym gate test --guards ./internal/darnengine ./contracts/stencils ./internal/langtable` passed before the commits,
and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, MEDIUM, the change description still describes the rule F1 removed: fixed.
- fix-code-consistency, MEDIUM, the same defect: fixed, merged with the line above.

## Disputed

## Deferred

## Handed to the parent

## Rulings
