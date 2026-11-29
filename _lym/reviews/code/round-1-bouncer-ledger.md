---
round: 1
ledger:
    - key: fabric-test-code-net-growth
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: takeoverkit-single-importer
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: shed-test-handwritten-board-file
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: deleted-engine-rows-unpinned-skip-wirings
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: origin-batten-parse-error-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: engine-glue-error-and-runner-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: lifecycle-seam-test-asserts-no-snapshot-fact
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-stand-in-inventory-row
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: orphaned-unmergeable-state-error
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: keeping-last-error-in-takeover-file
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.

The blocking items are the net growth of fabric's test code against the requirement that it shrink,
a test kit left with one importing package,
and a shed test that hand-writes the board's file.

The medium items are missing test coverage: skip wirings, the origin batten parse error, and engine error and runner paths.
Their fixes add test lines, which pulls against the test-growth item.

The rest are a seam test without fact assertions, a stale inventory row, a dead error type and a misplaced helper.
