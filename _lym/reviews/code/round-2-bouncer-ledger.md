---
round: 2
ledger:
    - key: reached-packages-extras-rule-untested
      rounds:
        - 1
      status: resolved
    - key: listener-held-toolchain-admission-untested
      rounds:
        - 1
      status: resolved
    - key: remove-item-deletes-wheels-after-failed-marker-removal
      rounds:
        - 1
      status: resolved
    - key: python-tag-fits-refuses-py3n
      rounds:
        - 1
      status: resolved
    - key: docs-say-listener-fetches-wheels
      rounds:
        - 1
      status: resolved
    - key: summary-stale-marker-layout
      rounds:
        - 1
      status: resolved
    - key: toolchain-admission-test-races-farm-hold
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: hand-written-uvlock-stand-ins
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1's six findings are resolved: the review's prior entries show each fix landed.
Round 2 raised two BLOCKING design findings, both introduced by the round-1 fixes.
The toolchain admission test asks for a lease before the listener holds the farm, so it fails under load.
The uv.lock texts in the farmlisten tests are written by hand, against PATTERN-test-stand-ins.
Both fixes are local corrections the finding text spells out, so each is marked mechanical.
