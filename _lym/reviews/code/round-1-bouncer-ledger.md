---
round: 1
ledger:
    - key: nudge-wait-ignores-keep-warm-cap
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: nudge-wait-exceeds-foreground-ceiling
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: foreground-line-ignores-nudge-verb
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: test-asserts-stencil-prose
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: docs-omit-nudge-wait
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised problems with how long the piecer's nudge waits for a reply:
the wait ignored the role's keep-warm cap and could outlast the one-hour foreground ceiling.
The rest are wording, test and doc consistency around the same change.
