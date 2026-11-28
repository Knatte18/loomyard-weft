---
round: 1
ledger:
    - key: core-repeats-engine-named-literals
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: boardengine-tests-restate-shared-support
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: scripted-teardown-seam-in-test
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: handwritten-parent-lookup-in-test
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: fabric-test-code-does-not-shrink
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: engine-reads-unheld-after-test-deletions
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: branch-stop-way-forward-rows-missing
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: unreachable-origin-retry-rows-vacuous
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: status-parse-errors-lost-file-name
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unseeded-board-and-namespace-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: reserved-adapter-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: seam-docs-claim-more-than-was-cut
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: doc-lists-omit-new-parts
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: unread-push-snapshot-fields
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: push-retry-log-lines-merged
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.

The weight sits in the tests the diff moves and deletes:
stand-ins and restated support in `internal/boardengine`, fabric test code that does not shrink,
and engine reads and rule branches left without a holder.
Shrinking fabric's tests and restoring holders pull against each other, so a later round has to check both together.

The remaining items concern production code and docs:
repeated literals in `internal/fabriccore/pushside.go`, parse errors, unread fields, merged log lines and doc wording.
