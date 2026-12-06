---
round: 2
entries:
  - key: config-area-exemption-host-git
    status: closed
    finding: F1
    reason: "Commit 29d04cb32 keeps the exemption and adds areacli.ConfigAreaFromHost (called in configcli RunE before runResolved), which takes only a single --set enabled=true|false over an area hub and writes it by symlink-free beneath-root writes with no git (aa6a43a6f makes it a rename); the test refuses --layer local and asserts the Bolt HEAD did not move."
---
