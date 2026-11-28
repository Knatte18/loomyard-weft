---
round: 1
ledger:
    - key: retile-verb-name-repeated-literal
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: full-home-trimmed-window-pulled-from-zone
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: failed-apply-strands-window-left-out-of-other-grid
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: apply-report-ignored-success-assumed
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: home-grid-rezones-non-hub-windows
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: reed-retile-verb-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: context-end-drops-report-and-records
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: other-output-drift-and-pid-guard-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: package-doc-omits-leave-reasons
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-omits-reedcli
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: multi-window-apply-unchecked-against-kwin
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: overview-row-places-verb-in-kwinplace
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: substring-checks-of-fixed-error-texts
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round.
The gating problems are one repeated-literal rule violation, three correctness faults in the retile flow
(trimmed members, failed applies, an unread apply report) and an untested verb.
The re-zoning of other windows on a home desktop awaits the parent's ruling.
