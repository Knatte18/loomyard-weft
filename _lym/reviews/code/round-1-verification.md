---
round: 1
entries:
  - key: template-copy-after-replay-install
    status: closed
    finding: F1
    reason: "2ba96a91b copies before boardkit.InstallReplay at all eight beamcli sites, drops the parent install in TestPush_BoardReplay and TestReconcileOrigin_OwnedElsewhere, and installs after each subtest's hub copy"
---
