---
round: 1
ledger:
    - key: symlinked-autorun-directory-escapes-list
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: under-lock-merge-head-lands-unchecked
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: approval-binds-head-not-reviewed-working-copy
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: approval-paths-never-checked
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: untented-agent-session-can-approve
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: failed-approval-comparison-misreported
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: lymdirs-doc-misses-approval-dir
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened seven keys.
The five gating ones concern two things: which heads and paths the landing halt covers (the symlinked directory and the merge under the parent lock), and what an approval binds and who may give it (the working copy, the recorded paths and the calling session).
The other two are a misleading halt reason when the approval comparison fails and a missing line in the `lymdirs` package doc.
