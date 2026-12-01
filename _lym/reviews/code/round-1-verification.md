---
round: 1
entries:
  - key: transcript-search-skips-pre-change-config-dirs
    status: closed
    finding: F1
    reason: "62235ef32 and 3fead547b add retiredAccountConfigDirs (accountconfig.go, ~/ expanded, non-list key skipped) that addAccountConfigDirs hands to add, with two TestLocateSessions rows, and summary.md's bullet is reworded."
  - key: account-key-and-names-declared-twice
    status: closed
    finding: F2
    reason: "62235ef32 declares AccountKey, AccountDefault and AccountAuto once in beamsetting.go and drops the runprofile, boardengine and claudeengine copies; every use references beamsetting and the packages build."
---
