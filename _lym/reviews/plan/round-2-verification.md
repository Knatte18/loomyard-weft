---
round: 2
entries:
  - key: squash-rules-in-engine-not-fabriccore
    status: closed
    finding: F16
    reason: "The plan files as the fixer left them list the owed push, the pull and the closing pull as actions: 02-squash-fold-rule.md adds ActionBoltSquashOwedPush and ActionBoardPull, BoltSquashFacts drops their flags and errors, and the rule reads the results from snapshot.Outcomes; 05-bolt-squash-verb.md adds runBoltSquashOwedPush, reuses runBoardPull, keeps boltSquashRead to pure reads with no memo, and sets env.sync = opts. The plan edits are not in git log, so this rests on the files."
---
