---
round: 2
ledger:
    - key: intake-filter-test-handwrites-hubissues-reads
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: dobbyengine-intake-seams-not-moved-to-real-wiring
      rounds:
        - 1
        - 2
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: intake-test-comment-overclaims-handle-check
      rounds:
        - 1
      status: resolved
    - key: inventory-list-closure-row-verdict-omits-board-half
      rounds:
        - 1
      status: resolved
    - key: summary-claims-unrecorded-issues-listing-unchanged
      rounds:
        - 1
      status: resolved
---
Round 2 resolved the three wording findings: the test comment, the List closure row and the `dobbyintake.go` summary bullet.
The two heavier findings persist.
The filter test still hand-writes `hubissues` reads, now classed `design` after the parent ruled it in scope.
The `dobbyengine` intake seam tests are still not moved onto the real wiring, with the stated reason disproved by the exported `dobbyengine.Run`.
Each carries two fix choices, so each is `design-wrong`.
