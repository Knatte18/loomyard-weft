---
round: 1
entries:
  - key: migration-warning-literal-key
    status: closed
    finding: F1
    reason: "Commit 7970eb52a builds the loadAccountConfig warning at accountmigrate.go:51 from keyName(retiredAccountsKey), so no literal key is left, and the reworded message no longer claims the list reads as absent."
  - key: migration-reads-layer-outside-configengine
    status: closed
    finding: F2
    reason: "Commit 7970eb52a reads the machine layer through configengine.Layers in readMachineAccountKeys (accountmigrate.go:58) and takes the LayerMachine doc, with no os.ReadFile left; LayerFile only forms the lock path, and the decision is read again under the lock at line 104."
---
