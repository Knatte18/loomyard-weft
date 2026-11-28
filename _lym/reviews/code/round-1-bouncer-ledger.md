---
round: 1
ledger:
    - key: recordwrite-engine-name-declared-twice
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: stored-record-probe-failures-lack-way-forward
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: record-seed-stuck-recoveries-stop-before-resume
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: no-test-row-unflagged-entry-stale-record-file
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: bootstrapstageseed-doc-omits-new-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-danger-blast-radius-omits-batten
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: absent-board-entry-read-differently-undocumented
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: loom-start-help-omits-stored-record-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: rm-way-forward-path-unquoted
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 opened every key above.
The gating ones are the doubled `RecordWrite` engine name and the probe failures without a way forward.
The resume coverage of the Record-Seed Stuck recoveries is a `decision` finding whose choice belongs to the run's parent.
