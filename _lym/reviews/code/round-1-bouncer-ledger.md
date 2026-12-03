---
round: 1
ledger:
    - key: digest-post-form-literals-redeclared
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: digest-wait-slug-keeps-colon
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: digest-renamed-entry-splits-group
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: digest-offboard-group-handle-order
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: digest-unparseable-board-reads-empty
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: digest-markdown-multiline-event-text
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: overview-report-module-omits-digest
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first pass over the new hub-event digest.
The gating findings concern the post forms the digest redeclares as literals,
and event-to-entry grouping: a slug stored with a trailing colon, and a renamed entry's older events.
The lower findings cover an off-board group's handle, an unparseable board, multi-line text in the markdown output
and the report module line in `docs/overview.md`.
