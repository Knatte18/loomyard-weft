---
round: 1
ledger:
    - key: strand-guid-path-traversal-launch-script
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: launch-scripts-placement-against-pattern-lym-files
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: launch-dir-not-in-guarded-paths
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: launch-script-dir-leaks-without-down
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: summary-names-derive-not-hash8
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: machine-wide-record-rules-misfit-launch-scripts
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: control-char-refusal-names-empty-dir
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: standalonestate-docs-omit-hash8
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: audit-severity-row-uses-former-launch-path
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised nine findings about moving reed's launch scripts out of the worktree to the per-user lym state directory.

The open concerns that gate are:

- an unchecked strand GUID from `reed.json` that can steer the script path back into the worktree;
- the new placement fitting neither the `.lym` rule nor the machine-wide rule of `PATTERN-lym-files`, which needs a parent decision;
- no session-start guard over the launch directory;
- launch script directories left behind when a worktree goes without `Down`.

The rest are a refusal message and documentation or test-naming corrections.
The record-rules finding is to be edited together with the placement decision.
