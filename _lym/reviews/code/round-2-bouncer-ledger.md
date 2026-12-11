---
round: 2
ledger:
  - key: strand-guid-path-traversal-launch-script
    rounds: [1]
    status: resolved
  - key: launch-scripts-placement-against-pattern-lym-files
    rounds: [1, 2]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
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
Round 2 reports eight of them resolved and raises no new one.

The placement finding stays open.
Ruling `arbiter-r1-c11ede` accepts the departure from `PATTERN-lym-files` on condition that a new commit ends with a named `Pattern-Departure:` trailer, and the round 2 review found no such commit.
The design question is settled by that ruling, so what remains is the commit, whose trailer wording the finding gives in full.
