---
round: 1
entries:
  - key: down-cause-dated-from-connection-since
    status: closed
    finding: F1
    reason: "adce9f011 and 610a70921: Farm.DownSince is stamped in recordHeld, which markDown, markBuildDown, markPeerDown, markUpdating and recordProvision all reach under h.mu; listenerLeaser.Farm dates the refusal by cmp.Or(DownSince, Since); a connected-farm test asserts farm-first waits; summary.md states the new behavior"
---
