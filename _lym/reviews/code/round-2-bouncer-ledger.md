---
round: 2
ledger:
  - key: detached-capture-child-after-merge-untested
    rounds: [1]
    status: resolved
  - key: unknown-phase-refusal-unreached-by-test
    rounds: [1]
    status: resolved
  - key: respawn-progress-write-absorbed-before-sample
    rounds: [1]
    status: resolved
  - key: plan-ahead-mark-not-cleared-without-record
    rounds: [1]
    status: resolved
  - key: ahead-check-arm-of-goto-guard-untested
    rounds: [1]
    status: resolved
  - key: damaged-merge-record-blocks-branch-point
    rounds: [1]
    status: resolved
  - key: lost-merge-record-stalls-resume
    rounds: [1]
    status: resolved
  - key: merge-parent-skips-clean-tree-check
    rounds: [1]
    status: resolved
  - key: dobby-notice-ignores-progress-record
    rounds: [1]
    status: resolved
  - key: respawn-comments-name-status-file-only
    rounds: [1]
    status: resolved
  - key: guard-admission-after-merge-untested
    rounds: [1]
    status: resolved
  - key: refusal-rows-miss-mixed-set-and-owed-way-forward
    rounds: [1]
    status: resolved
  - key: merge-record-fields-unasserted
    rounds: [1]
    status: resolved
  - key: child-progress-wiring-untested
    rounds: [1]
    status: resolved
---

Round 1 opened every key: missing test coverage, two behaviour gaps (Run-Shed's progress sampling order
and the plan-ahead mark left set when no record exists), merge-record robustness, the dobby notice and lagging comments.
Round 2 found all of them resolved in code and raised no new finding.
