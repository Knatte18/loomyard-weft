---
round: 1
entries:
  - key: quit-exit-orphans-holder-group
    status: closed
    finding: F1
    reason: "4dd125421 and 484a55b04: ender.quitRecord plans the record's units before SIGQUIT and runs them once the leader exits, returning SurvivorsError for survivors; the QuitRecord doc, runproc/doc.go, the pattern bullet, the summary and a group-member test row are updated."
---
