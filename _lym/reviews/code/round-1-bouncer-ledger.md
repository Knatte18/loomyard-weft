---
round: 1
ledger:
    - key: inject-forward-skip-tented-receiver-check
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: slack-budget-spent-before-post-stored
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: revival-aborts-on-unreadable-sibling-run-dir
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: dobby-panic-on-shrunk-events-file
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: no-test-reads-tented-record-through-creelcli-seam
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-creelconfig-row-omits-slack-budget
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-slack-hook-omits-budget-drop
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: landing-summary-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: hubmail-tented-comment-wrong-side
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: revival-test-messages-name-old-function
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised ten findings, all new.

Three are gating:

- Creel's inject and forward paths do not apply the tented-to-untented refusal that post and reply apply.
- The tented Slack byte budget is spent before the post or reply is stored, so refused or failed sends still count.
- An untented revival fails when any sibling run directory has no readable `run.json`.

The other seven are a possible out-of-range slice in the dobby tick, one test gap, three documentation or summary omissions, one wrong comment and stale test messages.
