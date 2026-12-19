---
round: 1
entries:
  - key: creelcli-flow-shared-daemon-per-hub
    status: closed
    finding: F1
    reason: "No fix commit, fix is the uncommitted _lym diff: D5 creelcli bullet and criterion now share daemon, socket and journal per hub (matching hubgeom/creelgeom.go), give cross-hub, hubs and state-breaking steps their own hubs or temp dir, and drop the per-step daemon claim"
  - key: deletion-bound-misses-subtests
    status: closed
    finding: F2
    reason: "No fix commit, fix is the uncommitted _lym diff: D6 Bound, D8 map bullet and D6 criterion now cover each deleted top-level test, subtest and table case, with the examples the finding lists"
  - key: boardtest-cap-zero-after-sync-merge
    status: closed
    finding: F3
    reason: "No fix commit, fix is the uncommitted _lym diff: D5 puts the merged sync flow in internal/boardengine, and D7 and its criterion drop boardtest's cap, leaving three caps"
---
