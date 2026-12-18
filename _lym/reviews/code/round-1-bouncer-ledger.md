---
round: 1
ledger:
    - key: flood-threshold-counts-only-unnamed
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: prompt-lists-each-waiting-issue
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: overview-claims-no-listing-names-whole-list
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: refused-start-leaves-flood-marked
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: intake-stencil-no-step-for-count-only-issues
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-autonomy-omits-flood-line
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so there is no prior ledger. All six findings are open.

- F1 (BLOCKING design) says the flood threshold counts only untrusted issues not yet named. The Goal means every untrusted open issue.
- F2 (MEDIUM scope) says `Prompt` still lists each waiting issue.
- F3 (MEDIUM consistency) says the overview sentence at :571 overclaims.
- F4 (LOW design) says a refused start leaves the flood mark set.
- F5 (LOW consistency) says the intake stencil has no step for issues named by count only.
- F6 (LOW consistency) says the overview's Autonomy section omits the flood.
