---
round: 2
ledger:
    - key: no-recorded-snapshot-reproduction
      rounds:
        - 1
      status: resolved
    - key: loose-windows-outside-zones
      rounds:
        - 1
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: root-cause-account-overclaims
      rounds:
        - 1
      status: resolved
    - key: desktop-capacity-count-unchecked
      rounds:
        - 1
      status: resolved
    - key: parent-title-assertion-loose
      rounds:
        - 1
      status: resolved
    - key: no-entry-anchor-one-desktop-unpinned
      rounds:
        - 1
      status: resolved
    - key: fallback-field-doc-narrow
      rounds:
        - 1
      status: resolved
---
Round 1 raised seven findings: the stand-in anchor change did not cover the board entry's asks for a recorded reproduction,
zoned windows and a checked capacity count,
the change description overclaimed the cause, and there were two test gaps and one narrow field doc.

Round 2 holds all of these resolved except the zones ask.
That key now also carries the desktop left over capacity without a placement:
the recordings show the grid cut to capacity in `internal/kwinplace/retile.go#gridOrder`, which leaves the excess windows loose.
The review asks for those windows to move to a later desktop with room, or for a parent entry that narrows the scope.
