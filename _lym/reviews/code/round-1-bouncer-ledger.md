---
round: 1
ledger:
    - key: status-abandoned-second-home
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: standing-prohibitions-behind-pointer
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: parent-filter-reads-board-not-origin-record
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: local-layer-drops-request-pointer
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: moved-cross-references-lost-file
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so no earlier ledger exists.
F1 maps to `status-abandoned-second-home`, F2 to `standing-prohibitions-behind-pointer`, F3 to `parent-filter-reads-board-not-origin-record`, F4 to `local-layer-drops-request-pointer`, and F5 to `moved-cross-references-lost-file`.
F4 is marked `design-wrong` because its fix names no site and leaves open which lookup skips the local layer, so the fixer's choice needs a fresh review.
