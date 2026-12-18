---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

F1 is a `decision`-class finding held by the parent, so it is left out of this report.

## Changes

- F2, commit `5c8bca73e`:
  `internal/seatengine/table.go` rewords `validateStencil`'s doc line and its refusal to name an include `stencilstore` left unresolved, with the way forward the review proposed.
  The gate then failed two `TestTable_Validate` rows that asserted old texts, so `internal/seatengine/table_test.go` changed too:
  - "an included block that includes": the fragment now holds the non-bare `{{template "seat-directive-advisor" .}}`, since a bare include now resolves in place; it expects the new message.
  - "an unreadable included block": it expects the message `stencilstore` now gives for a missing included stencil.
  No row is added or dropped, so test economy holds.
  Neither row was red-checked by breaking the code; a fork judged by reading that both rows fail with the check at `table.go:518` removed.
- F3, commit `1d041eee7`: `internal/shedrecipe/recipe.go` replaces the `DefaultEngine` comment with the one the review proposed.

The gate (`lym gate test --guards ./internal/seatengine ./internal/shedrecipe`) passed after the test rows changed, and `lym loom lint-comments` returned ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  It noted `docs/research/one-instruction-per-job.md:65`, which still says "one level deep"; the review did not name it and it is a study table, so I left it.
  `internal/stencil/stencil.go` keeps its own one-level rule and needs no change.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
