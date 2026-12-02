---
round: 1
ledger:
    - key: pacing-keys-named-bare-in-reference-doc
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: window-name-literals-beside-constants
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: launch-path-writes-reservations-out-of-scope
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: switchaccount-doc-describes-removed-pick
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: template-comment-describes-removed-pick
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: overview-omits-accounts-block
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: accountauto-doc-describes-removed-pick
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: first-stamp-without-activity-drops-reservation
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: passed-window-shows-old-use-beside-fresh-forecast
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: tautological-factor-name-assertion
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: beam-status-still-claims-to-change-nothing
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-names-less-than-diff-breaks
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised twelve findings, in order F1 to F12 as the keys above.
Two are BLOCKING consistency findings against PATTERN entries; four are MEDIUM, one of them scope.
The three `design` findings are LOW.
No earlier ledger exists, so nothing carries forward.
