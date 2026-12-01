---
round: 2
ledger:
  - key: adopt-pair-loop-refusal-way-forward
    rounds: [1]
    status: resolved
  - key: new-worktree-keeps-stale-account-row
    rounds: [1]
    status: resolved
  - key: adopt-account-refusal-untested
    rounds: [1]
    status: resolved
  - key: teardown-account-row-drop-untested
    rounds: [1]
    status: resolved
  - key: listing-account-decision-untested
    rounds: [1]
    status: resolved
  - key: dobby-tick-board-read-per-run
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: readme-account-column-shape
    rounds: [1]
    status: resolved
  - key: summary-blast-radius-understated
    rounds: [1]
    status: resolved
  - key: unread-chain-leaves-account-zero
    rounds: [1]
    status: resolved
  - key: absent-beam-error-refused-way-forward
    rounds: [1]
    status: resolved
  - key: takeover-local-pair-not-reresolved
    rounds: [1]
    status: resolved
  - key: account-doc-names-retired-pin-key
    rounds: [1]
    status: resolved
  - key: stale-parent-chain-wording
    rounds: [1]
    status: resolved
  - key: plain-project-run-settings-test-not-tier0
    rounds: [1]
    status: resolved
  - key: beam-setting-absent-beam-branch-untested
    rounds: [1]
    status: resolved
  - key: pattern-background-summary-drift
    rounds: [1]
    status: resolved
---

Round 1 raised sixteen findings; round 2 reports all but one resolved.
The open one is the dobby tick's board reads: the fix for round 1 moved the land notice and run watch onto one reading per tick, but the autonomy reads in the Runs, RunsOf and Severe.Level seams still read the board once per run.
The fix needs a board-entries variant of the autonomy lookup and a concurrency-safe tick reading, so it counts as a design change.
