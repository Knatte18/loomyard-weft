---
round: 1
ledger:
    - key: snapshot-zoneof-test-only
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: desktop-config-key-literals
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: kwinplace-doc-rule-for-others
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: contract-test-no-recording-compare
      rounds:
        - 1
      status: open
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: machinecli-kwinplace-stand-in
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: stale-worktree-list-drops-entries
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: older-child-overwrites-newer-entry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: removed-home-desktop-never-replaced
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: relative-dir-breaks-handoff
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: no-hub-checkout-gets-bolt-tree
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: window-command-process-group-all-callers
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: hermetic-allowlist-widened
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: apply-report-use-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: placement-request-resolution-unasserted
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: sigterm-cancel-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: lowest-priority-output-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: handterminalwindow-main-path-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unusable-parent-desktop-becomes-home
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: minimized-window-loses-order-key
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: one-row-grid-single-width-pass
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: planner-boundary-rows-missing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: runner-polling-args-cache-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: lock-overlap-tests-force-no-overlap
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: tier3-described-llm-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: unload-drops-load-state-error
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: small-error-paths-uncovered
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, and every key is open.
The findings fall into four groups: repository-rule violations, places-file and hand-off correctness,
test coverage gaps, and small documentation or error-path items.
The `machinecli` stand-in is the one finding that needs a choice between remedies and not a local correction.
