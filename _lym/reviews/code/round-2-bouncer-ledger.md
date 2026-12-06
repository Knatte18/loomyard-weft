---
round: 2
ledger:
  - key: source-key-stale-after-edit-during-build
    rounds: [1, 2]
    status: resolved
  - key: farm-source-key-never-repeats
    rounds: [1, 2]
    status: resolved
  - key: git-status-once-claim-overreaches-farm-call
    rounds: [1, 2]
    status: resolved
  - key: prebuild-scenario-test-loosened-without-trailer
    rounds: [1, 2]
    status: resolved
  - key: failed-tree-identity-rewrite-keeps-pre-fixer-identity
    rounds: [1, 2]
    status: resolved
  - key: prebuilt-store-docs-omit-source-index-entries
    rounds: [1, 2]
    status: resolved
---

Round 1 raised six findings: two design findings at MEDIUM and four lower consistency or design findings.
Round 2 resolved all six and raised none.
The review's rejected residuals, an edit made and undone during a build and a commit made during a slot wait, are LOW and were not raised.
