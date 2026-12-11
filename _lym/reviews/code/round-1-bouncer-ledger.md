---
round: 1
ledger:
  - key: replay-waives-record-lock-unchecked-writer
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: orch-role-contract-forbids-body-edit
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: record-warning-doc-misstates-new-warning
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runlock-test-helper-doc-displaced
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pawlrecipe-test-comment-states-old-lock
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings on the change that lets the operator or an orch correct a record-held project's body.

The gating one is in the replay path (`internal/boardengine/replay.go`).
It waives the record lock for every replayed body change, including one whose local write ran before the record was held and so had no writer check.
It also notes that no test covers a replayed body change on either side of the lock.

The other four are text that disagrees with the new behaviour or sits in the wrong place: the orch role contract, the `RecordWarning` field comment, a test helper's doc comment and a pawl recipe test comment.
