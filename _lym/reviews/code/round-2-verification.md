---
round: 2
entries:
  - key: second-exported-farm-server-start
    status: closed
    finding: F16
    reason: "Commit 3ee7ad88b removes StartFarmAsNamespaceRoot and startFarmIn, StartFarm grants CAP_SYS_RESOURCE with its doc naming the sysctl write, and the nested-refusal row calls lymbin.StartFarm with the sh wrapper."
---
