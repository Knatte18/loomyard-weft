---
round: 2
ledger:
    - key: snapshot-zoneof-test-only
      rounds:
        - 1
      status: resolved
    - key: desktop-config-key-literals
      rounds:
        - 1
      status: resolved
    - key: kwinplace-doc-rule-for-others
      rounds:
        - 1
      status: resolved
    - key: contract-test-no-recording-compare
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: machinecli-kwinplace-stand-in
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: stale-worktree-list-drops-entries
      rounds:
        - 1
      status: resolved
    - key: older-child-overwrites-newer-entry
      rounds:
        - 1
      status: resolved
    - key: removed-home-desktop-never-replaced
      rounds:
        - 1
      status: resolved
    - key: relative-dir-breaks-handoff
      rounds:
        - 1
      status: resolved
    - key: no-hub-checkout-gets-bolt-tree
      rounds:
        - 1
      status: resolved
    - key: window-command-process-group-all-callers
      rounds:
        - 1
      status: resolved
    - key: hermetic-allowlist-widened
      rounds:
        - 1
      status: resolved
    - key: apply-report-use-unpinned
      rounds:
        - 1
      status: resolved
    - key: placement-request-resolution-unasserted
      rounds:
        - 1
      status: resolved
    - key: sigterm-cancel-unpinned
      rounds:
        - 1
      status: resolved
    - key: lowest-priority-output-unpinned
      rounds:
        - 1
      status: resolved
    - key: handterminalwindow-main-path-untested
      rounds:
        - 1
      status: resolved
    - key: unusable-parent-desktop-becomes-home
      rounds:
        - 1
      status: resolved
    - key: minimized-window-loses-order-key
      rounds:
        - 1
      status: resolved
    - key: one-row-grid-single-width-pass
      rounds:
        - 1
      status: resolved
    - key: planner-boundary-rows-missing
      rounds:
        - 1
      status: resolved
    - key: runner-polling-args-cache-unpinned
      rounds:
        - 1
      status: resolved
    - key: lock-overlap-tests-force-no-overlap
      rounds:
        - 1
      status: resolved
    - key: tier3-described-llm-only
      rounds:
        - 1
      status: resolved
    - key: unload-drops-load-state-error
      rounds:
        - 1
      status: resolved
    - key: small-error-paths-uncovered
      rounds:
        - 1
      status: resolved
    - key: recorded-exec-handwritten-failure
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: window-test-raw-getwd
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised repository-rule violations, places-file and hand-off correctness, test coverage gaps,
and small documentation or error-path items.
Round 2 found the earlier fixes holding, apart from the `machinecli` stand-ins.

Four findings are open after round 2, all BLOCKING:

- The `machinecli` stand-ins for `kwinplace` need a ruling from the run's parent, since neither remedy is a local correction.
- The contract test still compares too little with the recordings.
  This is mapped to the round 1 contract-test key.
- The stand-in in the `kwinplace` runner tests answers a hand-written failure.
- The window test in `reedcli` calls raw `os.Getwd`.
