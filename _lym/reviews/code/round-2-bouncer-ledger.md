---
round: 2
ledger:
  - key: local-layer-retired-value-way-forward
    rounds: [1]
    status: resolved
  - key: other-machine-worktrees-not-carried
    rounds: [1]
    status: resolved
  - key: merge-danger-blast-radius-mixed-builds
    rounds: [1]
    status: resolved
  - key: both-renames-one-run-settings-untested
    rounds: [1]
    status: resolved
  - key: orch-role-no-rule-for-unattended-notice
    rounds: [1]
    status: resolved
  - key: research-docs-keep-old-level-name
    rounds: [1, 2]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised two MEDIUM findings on carrying the retired value `unattended` over to `full`, and four LOW findings.
Round 2's review marks both MEDIUM findings and three of the LOW ones resolved.
The one remaining item is that the research documents still name the level `unattended`.
The review reports that the parent ruled it in scope, and its finding states the edits line by line.
