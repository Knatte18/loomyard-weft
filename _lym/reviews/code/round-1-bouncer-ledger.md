---
round: 1
ledger:
    - key: floor-rule-in-engine-untested
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: stampless-slug-pruned-before-floor
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: weft-pull-ended-read-unbounded
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: no-floor-without-single-outside-parent
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: history-paging-and-floor-wiring-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: local-commits-doc-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1: the six ledger entries map in order to the review's F1 to F6.

The change bounds the ended-set walk with a floor to stop `lym fabric pull` from spinning.
The open points all concern that floor: where its rule lives and that no tier0 row pins it; a slug with no created stamp that the floor can hide; callers and local-commit shapes that still get no floor; no test of paging or floor wiring; and two doc comments.

`no-floor-without-single-outside-parent` waits on the parent's choice between accepting the unbounded walk for those shapes and building the pre-lock split the record names.

Not yet settled by any review: the lock context of the `goneEntryEnded`, `landingRunDone` and `readOriginEnded` callers, which pass an empty floor.
