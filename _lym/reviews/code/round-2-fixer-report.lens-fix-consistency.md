No findings.

No `-test-shared-userns`, `SharedUserNamespace`, `sharedUserNamespace`, `StartFarmAsNamespaceRoot` or `startFarmIn` is left outside `_lym` and `.lym`.
Both callers of `shrinkRAMRoot` were changed and start the farm first.

Tool calls: one grep of the farm tests, `farmserve/doc.go` and `lymbin` for mount, unshare and capability wording.
