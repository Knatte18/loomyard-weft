---
round: 1
ledger:
  - key: recovered-batch-digest-drops-earlier-renames
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: failed-batch-renders-none-for-uncomputed-lists
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: rename-newline-breaks-progress-block
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stencil-only-implementer-output-sentence-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four LOW findings on the digest lists rendered into a resumed Master's progress, and none gates.

- `recovered-batch-digest-drops-earlier-renames` (F1): the persisted digest holds only the recovery attempt's renames, while the stencil presents the lines as the batch's lists.
  Its fix is a choice between qualifying the stencil and widening what is persisted.
- `failed-batch-renders-none-for-uncomputed-lists` (F2): a `failed` batch prints `none` for lists that were never computed.
- `rename-newline-breaks-progress-block` (F3): unchecked rename text can break out of the indented block.
- `stencil-only-implementer-output-sentence-stale` (F4): an older stencil sentence disagrees with the new progress lines.
