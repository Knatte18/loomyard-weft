---
round: 1
ledger:
    - key: slackpost-opening-slug-trailing-colon
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: hubreconcile-local-override-files-not-snapshotted
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: pidfd-einval-change-unrequested
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: hubevents-doc-claims-every-config-writer-records
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: chase-event-recorded-without-orch-strand
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings.

- F1 (`slackpost-opening-slug-trailing-colon`): `openingSlug` keeps the colon on the slug word, so the event names a nonexistent entry.
- F2 (`hubreconcile-local-override-files-not-snapshotted`): the walk's snapshot omits `.lym/config` local files.
- F3 (`pidfd-einval-change-unrequested`): an unrequested pidfd change is the parent's call.
- F4 (`hubevents-doc-claims-every-config-writer-records`): a doc sentence overclaims.
- F5 (`chase-event-recorded-without-orch-strand`): a chase no orch received is recorded as a chase.
