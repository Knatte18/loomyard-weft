---
round: 1
entries:
  - key: stage-tmpdir-not-run-or-session-dir
    status: closed
    finding: F1
    reason: "fdd6c5070: restoreRequest passes lymtemp.SessionDir(root.Path(), runDir) as Request.TempDir, runStage sets TMPDIR and the write grant from it, the <runDir>/tmp mkdir and tempDirName are gone, and the docs are updated"
  - key: restore-tent-reads-lym-credentials
    status: closed
    finding: F2
    reason: "fdd6c5070 and 556dcb5bf: the read+exec rule on / is replaced by stage.go#readRules except-grants that leave out githubclient.CredentialDir, old-place token files, gh hosts.yml and fnm npmrc files, for HOME and the account home; restorebytes/doc.go states the reach"
---
