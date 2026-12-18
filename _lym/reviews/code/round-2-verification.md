---
round: 2
entries:
  - key: gitrepo-push-destination-unpinned-git-spawn
    status: closed
    finding: F1
    reason: "46a21ae10 (doc in 7b46ba020): ConfiguredRemoteURL passes gitAllowed=false through configFor to readConfigInProcess and configSources, which use only systemConfigFile.known() and never listConfig or git var; RemoteURL still passes true"
---
