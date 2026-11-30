---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed change retags every set leaf from the pristine template. That is not made: the template's tag is taken only where the leaf holds text, and never from a null or list node. Taking it always refuses a fraction the file holds on a float key the template spells as an integer (internal/batcher/config.go declares Budget *float64, internal/batcher/template.yaml spells budget as an integer), and it drops the !!int the file holds on a null template key (internal/battenshed/template.yaml:9), so a later fraction lands as !!float. The same lookup also covers a name the template lacks, through its entry leaf, which the proposal left on existing's tag."
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

Commit `19d7d6b20` (F1, F2, F3, F5):

- F1: `scalarSetTag` gives a value the leaf's tag cannot decode `!!str` when it is text, and keeps the leaf's tag when it resolves to another scalar type.
  Added the `max_runs=1.5` refusal row to `TestDispatchSet` and the `port=abc` row to `TestSetSparse`.
- F2: `SetValues` stops taking a text leaf's tag from the existing file.
  Added `TestSetValues` rows for a boolean set back over text, and for a number set over text under a name the template lacks.
- F3: added the `TestSetValues` row setting text over a boolean leaf.
- F5: reworded the three entry-leaf sentences in `set.go`, `layers.go` and `doc.go`, and updated the doc comments of `scalarSetTag`, `SetValues` and `SetSparse`.

Commit `7d5b3bb8d` (self-check):

- F2: narrowed the template-tag lookup to text leaves and to scalar, non-null template nodes, with two `TestSetValues` rows.
- Doc comments now say a value that is no scalar is written as text.

A third commit rewraps the doc comments both commits added in `set.go`, `layers.go` and `doc.go`:
one sentence per line, each line under 120 characters.
It changes comments only.

The change description `_lym/landing/summary.md` (title, Change and Tests) matches both commits, and `lym loom validate-description` passes.

`lym gate test ./internal/yamlengine ./internal/configcli ./internal/configengine ./internal/dobbyengine` after the second change: 1470 passed, 0 failed, 2 skipped.
The same command after the comment rewrap passed with no failures.

Behaviour left as it is on main:

- `SetSparse`, and a first set, still write a fraction on a null template key as `!!float`.
- `SetSparse`, and a first set, still refuse a fraction on a float key the template spells as an integer.

## Self-check

- fix-code-correctness, LOW, a fraction on a null-template integer key lands on the `SetValues` re-set path: fixed.
  The `SetSparse` and first-set half is unchanged from main.
- fix-code-correctness, LOW, an empty `--set key=` follows the template tag, undocumented: fixed.
  Only a text leaf now takes the template tag, so an existing null or number keeps its own, and the doc comment states the text case.
- fix-consistency, LOW, the change description's Tests section is stale: fixed.
- fix-consistency, LOW, the change description's title contradicts the Change section: fixed.
- fix-consistency, LOW, doc comments do not cover a value that is no scalar: fixed.
- fix-proposal, MEDIUM, a fraction a float key takes is refused on the `SetValues` path: fixed.
- fix-affected-set, LOW, a list entry node's tag is applied to a scalar leaf: fixed.
- fix-affected-set, LOW, the change description's Tests section omits the added rows: fixed, merged with the fix-consistency finding.

## Disputed

## Deferred

## Rulings
