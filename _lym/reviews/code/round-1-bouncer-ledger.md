---
round: 1
ledger:
    - key: holder-record-write-follows-symlink
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: holder-unrecorded-on-windows-unstated
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: holder-pid-namespace-and-reuse
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: bounded-waits-without-holder
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: cleanup-orphan-age-reset-by-lock-write
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: ticket-never-written-comment-false
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: command-cut-message-body-claim
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: free-lock-described-as-held
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: holdernote-comment-names-callers
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened nine findings, all on the new holder record that an exclusive lock take writes into the lock file and on the refusals that quote it.

The gating group is the write itself (it follows a link at the lock path), what the record can identify (nothing on Windows, a bare pid across PID namespaces and pid reuse), the bounded waits that still name no holder, and the orphan-age reset in batten cleanup caused by lock files now being rewritten.

The rest is prose: a stale ticket comment, an overstated claim about the command cut, the wording for a free lock, and a doc comment naming its callers.
