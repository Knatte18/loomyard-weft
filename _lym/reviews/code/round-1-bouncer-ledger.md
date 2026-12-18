---
round: 1
ledger:
    - key: neve-study-preamble-and-index-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: caller-cap-widened-without-loosened-check-trailer
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: changed-smoke-test-unrun-not-named-in-description
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: description-miscounts-starts-and-misnames-roles
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: description-idle-time-claim-without-figures
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised five consistency findings and no design, scope or decision finding.
The review reports that the diff does what the decision record's amended entry asks.
What is open concerns the Neve study's preamble and index entry (F1), the commit trailers (F2) and the change description `_lym/landing/summary.md` (F3, F4, F5).
