---
round: 1
ledger:
    - key: guard-pass-leaves-run-tests-on-unrun-list
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: research-preamble-not-updated
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: weaver-pass-clears-unrun-record
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: describe-reviewer-lacks-unrun-list
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: no-test-record-reaches-describe
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: weaver-test-does-not-cover-log-read
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: figure-reaches-changed-code-check-lost
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
---
Round 1: seven findings, all new.

The central theme is the unrun-tests record that Describe is told from.
A guard pass that runs a listed test leaves it on the list, and Weaver's passing verify drops tests its call never reported on.
The Describe reviewer is not given the list, and no test shows the record reaching Describe.
Apart from that theme, the research report's preamble and index entry are stale, the Weaver assertion passes without the log being read, and one check on a description's figures has no replacement.
