---
round: 1
ledger:
  - key: replayed-hooks-run-bare-lym-from-path
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: random-run-id-defeats-launch-match
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: fixer-fixed-cannot-serve-culprit-row
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: live-config-dir-recording-unbounded
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: runtime-os-skip-breaks-test-speed
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: merged-creel-stop-command-in-hub
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: root-comparison-sweeps-lym-and-git-writes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: effects-have-no-snapshot-position
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: derived-values-not-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: runner-sleeps-bypass-replay-clock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: seams-miss-spawned-hook-environment
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: tier0-events-need-hand-written-format
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: fix-review-session-has-no-scenario
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: spent-rows-lose-no-report-end-and-turn-hooks
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: row-fixer-config-mismatches-scenario
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: stand-ins-background-keeps-one-module
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: scenario-fixtures-and-spec-source-deferred
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: peer-run-changes-mergeresolve-and-inventory-doc
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: tier3-recording-approval-left-to-mid-run
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: capture-step-changes-recorded-settings
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The review judges the stand-in's boundary right and finds the faults in its mechanisms:

- what the replayed hooks and spawned processes execute and read;
- which run values, derived paths, times and file effects a replay can bind and order;
- what a recording may take from the operator's live config directory;
- whether the recorded scenarios can answer the queue rows they replace.

Two questions are for the run's parent: the order against the peer run `fabric-core-merge-landing`,
and the operator's approval of the `tier3` recordings or a fallback without them.
