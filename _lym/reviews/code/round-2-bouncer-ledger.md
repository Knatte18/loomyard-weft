---
round: 2
ledger:
    - key: fabric-test-code-net-growth
      rounds:
        - 1
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: takeoverrun-not-parallel-comment-incomplete
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: takeoverkit-single-importer
      rounds:
        - 1
      status: resolved
    - key: shed-test-handwritten-board-file
      rounds:
        - 1
      status: resolved
    - key: deleted-engine-rows-unpinned-skip-wirings
      rounds:
        - 1
      status: resolved
    - key: origin-batten-parse-error-untested
      rounds:
        - 1
      status: resolved
    - key: engine-glue-error-and-runner-paths-untested
      rounds:
        - 1
      status: resolved
    - key: lifecycle-seam-test-asserts-no-snapshot-fact
      rounds:
        - 1
      status: resolved
    - key: stale-stand-in-inventory-row
      rounds:
        - 1
      status: resolved
    - key: orphaned-unmergeable-state-error
      rounds:
        - 1
      status: resolved
    - key: keeping-last-error-in-takeover-file
      rounds:
        - 1
      status: resolved
---
Round 1 raised the net growth of fabric's test code, a single-importer test kit, a hand-written board file in a shed test,
missing coverage, and several small consistency items.
Round 2 found all of them resolved except the test growth, which is now ruled in scope and measured at +885 lines.
The round 1 fixes added to that figure.

Round 2 added one key: the not-parallel comment above `TestTakeOverRun` names only part of the shared state.

The round 2 review also noted, without raising them as findings, a lost check on a handed-over run's condition in `replay.go`
and a hand-kept merge-reason list that nothing compares with the declared constants.
