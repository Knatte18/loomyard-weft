---
round: 2
entries:
  - key: runner-answer-line-forgeable
    status: closed
    finding: F1
    reason: "bdae58307 and 7f61793e1: addInOwnStart closes a second runner before refuseGitlinks in stageThroughCopy and treeOverTip; runner.go puts a per-start secret on every request and answer line; forged-line tests, docs and summary counts updated."
---
