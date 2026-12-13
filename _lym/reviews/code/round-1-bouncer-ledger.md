---
round: 1
ledger:
    - key: foreign-record-done-fact-only-in-lym-cache
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: failed-rerender-after-refresh-never-retried
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: other-machine-hub-origin-read-not-built
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: foreign-plain-project-all-members-landed-stays-open
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: foreign-entry-shown-by-slug-before-first-read
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: design-wrong
    - key: gone-told-memory-not-cleared-on-reopen
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: told-memory-write-failure-repeats-line-and-warnings
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: boardcli-doc-after-cell-says-slugs
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: boardengine-doc-contradicts-user-note-and-foreign-rules
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-note-section-order-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pending-dependencies-field-doc-slugs-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised 11 findings, all open: 1 BLOCKING, 3 MEDIUM, 6 LOW, 1 NIT.

The centre of the round is the record of other hubs' entries (`foreign-waits.json`). Its placement under `.lym` is reported as breaking `PATTERN-lym-files`. Its refresh is reported to lose a rerender, and its done judgement to miss a plain project with all members landed.

The other-machine origin read named by the goal is unbuilt and awaits the parent's ruling.

The rest are dobby notice memory faults, the slug shown before a first read, and stale docs.
