---
round: 1
ledger:
    - key: anchormove-rules-stay-in-engine
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: moveweft-undo-error-replaces-cause
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: remeasure-doc-not-final-tree
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: fabric-test-code-grows
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: originnamespaceat-test-loosened-no-trailer
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: treeanchor-anchoredfileat-assertions-removed
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: anchor-failed-look-branches-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: livestate-stale-mangled-comments
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: anchor-rollback-fails-on-old-anchor-look
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.

The largest open item is the anchor content move, whose decisions have not moved to the core.
The others are one lost error cause in the integration undo path, a measurement doc taken before the final tree,
net growth of fabric's test code, test assertions weakened or removed, a coverage gap and two nits.

The remeasure doc's figures depend on the tree the other fixes leave, so that item is settled only against the final tree.
