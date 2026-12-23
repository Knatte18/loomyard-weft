---
round: 1
ledger:
    - key: coordinator-merge-verbs-refused-to-sampler
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tree-sitter-link-rule-forbids-new-packages
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: merge-in-step-lacks-branch-and-precondition
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: unrun-tree-sitter-link-test-not-named
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: hubview-test-change-out-of-scope
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: lead-output-path-rerun-and-subdir-anchor
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: closing-gate-call-not-whole-tree
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: eslint-prose-read-as-directive
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: go-example-expected-output-passes-as-comment
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: lym-files-cache-list-lacks-rewrite-plans
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: rewrite-new-help-overstates-where-it-runs
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opens the record with eleven findings, all open.
The weightiest are in the coordinator text: the merge step it gives is refused to its reader by the role guard, and as written it also lacks its branch and precondition.
The guard fix changes which roles may run the merge verbs, so it is new text for a fresh reviewer.
The review notes a size cap with one line of room, and that dropping the out-of-scope hub view test change frees the lines the guard fix needs.
