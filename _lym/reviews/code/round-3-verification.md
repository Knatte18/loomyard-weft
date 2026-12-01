---
round: 3
entries:
  - key: transcript-search-lost-after-retired-accounts-unset
    status: closed
    finding: F1
    reason: "2f817e61b exports shuttleengine.RunDirRoot and adds addRecordedConfigDirs in transcriptread.go, which adds each kept run directory's account.json config_dir via readLaunchedAccount with Warn-and-skip, on the same l.AnchorPath() the Runner uses; a test row with no retired keys finds the .claude-work session, and 45d90ed11 and 578f2ed07 update the comments and doc.go."
---
