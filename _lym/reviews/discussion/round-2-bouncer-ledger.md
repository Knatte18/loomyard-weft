---
round: 2
ledger:
  - key: replayed-hooks-run-bare-lym-from-path
    rounds: [1]
    status: resolved
  - key: random-run-id-defeats-launch-match
    rounds: [1]
    status: resolved
  - key: fixer-fixed-cannot-serve-culprit-row
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: live-config-dir-recording-unbounded
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: runtime-os-skip-breaks-test-speed
    rounds: [1]
    status: resolved
  - key: merged-creel-stop-command-in-hub
    rounds: [1]
    status: resolved
  - key: root-comparison-sweeps-lym-and-git-writes
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: effects-have-no-snapshot-position
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: derived-values-not-bound
    rounds: [1]
    status: resolved
  - key: runner-sleeps-bypass-replay-clock
    rounds: [1]
    status: resolved
  - key: seams-miss-spawned-hook-environment
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: tier0-events-need-hand-written-format
    rounds: [1]
    status: resolved
  - key: fix-review-session-has-no-scenario
    rounds: [1]
    status: resolved
  - key: spent-rows-lose-no-report-end-and-turn-hooks
    rounds: [1]
    status: resolved
  - key: row-fixer-config-mismatches-scenario
    rounds: [1]
    status: resolved
  - key: stand-ins-background-keeps-one-module
    rounds: [1]
    status: resolved
  - key: scenario-fixtures-and-spec-source-deferred
    rounds: [1]
    status: resolved
  - key: peer-run-changes-mergeresolve-and-inventory-doc
    rounds: [1]
    status: resolved
  - key: tier3-recording-approval-left-to-mid-run
    rounds: [1]
    status: resolved
  - key: capture-step-changes-recorded-settings
    rounds: [1]
    status: resolved
---

Round 1 raised faults in the stand-in's mechanisms and two questions for the run's parent.
Round 2 finds most of them closed, and added decision-record entries settle both parent questions.

Five keys stay open, each narrowed to what the round-1 fix left out:

- the worktree-root comparison still takes lym's other `.lym/` writes and archived scratch reports;
- a hook has no stated order against the writes its own snapshot shows, nor a way to be snapshotted;
- edit-record stamps come from `Claude.now`, outside the stamp-time variable;
- the landingshed fixture leaves out the row name and the fix-cap bound, and fix-review rows keep their own change;
- the secret refusal misses escaped and partial secrets.
