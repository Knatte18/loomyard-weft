---
round: 3
ledger:
  - key: strand-guid-path-traversal-launch-script
    rounds: [1]
    status: resolved
  - key: launch-scripts-placement-against-pattern-lym-files
    rounds: [1, 2]
    status: resolved
  - key: launch-dir-not-in-guarded-paths
    rounds: [1]
    status: resolved
  - key: launch-script-dir-leaks-without-down
    rounds: [1]
    status: resolved
  - key: summary-names-derive-not-hash8
    rounds: [1]
    status: resolved
  - key: machine-wide-record-rules-misfit-launch-scripts
    rounds: [1]
    status: resolved
  - key: control-char-refusal-names-empty-dir
    rounds: [1]
    status: resolved
  - key: standalonestate-docs-omit-hash8
    rounds: [1]
    status: resolved
  - key: audit-severity-row-uses-former-launch-path
    rounds: [1]
    status: resolved
---
Round 1 raised nine findings about moving reed's launch scripts out of the worktree to the per-user lym state directory.
Round 2 resolved eight of them.
The placement finding stayed open until a commit carried the `Pattern-Departure:` trailer that ruling `arbiter-r1-c11ede` requires.
Round 3 found that trailer, word for word, on the empty commit 75d7d0e5 and raised no new findings, so every key is now resolved.
