---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The literal is gone, but the clause reads \"its items joined into one\" and not \"joined on one line\": after F1 an item that is a multi-pair mapping or a nested list renders over several lines, so the joined value need not be one line."
---

## Changes

- F1 (`c7f25147d`): `joinScalarSequence` is now `joinSequence` and renders every item as text, a non-scalar item through `yaml.Marshal`.
  The doc comments of it and of `UnmarshalYAML` are reworded to match.
  The unverified fact holds: the test row shows a one-pair mapping item renders as `the plan: names none`.
  Long items are not folded, since the yaml.v3 emitter's default width is unlimited.
- F1 test: the second `reason` item and the expected hand-on text in `TestRelay_AnswersAQuestionAtEveryLevel` now hold `: `.
  Red-checked in tier0 with the non-scalar branch returning early: the test ran and failed at `answerer_test.go:161`, where no run post reached the orch.
- F2 (`111995e7a`): the package doc names no separator literal.
- Self-check (`3a050fb00`): an alias item reads as what it refers to, and the `joinSequence` doc comment says "An unquoted item".
  No test was added for the alias item, a shape an answerer is unlikely to write.

## Self-check

- fix-code-correctness, LOW, alias item reads as `*name`: fixed.
- fix-code-consistency, LOW, doc comment omits "unquoted": fixed.
- fix-proposal, LOW, alias item reads as `*name` (same as the correctness finding): fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
