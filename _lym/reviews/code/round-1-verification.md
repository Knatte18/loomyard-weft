---
round: 1
entries:
  - key: red-first-overlay-routed-to-farm
    status: closed
    finding: F1
    reason: "fc3140161 makes farmRoute return false on an overlay flag in the call's words, adds stay-local rows and documents it in gatecli/doc.go; e3ad49f43 also keeps temp-checkout runs local."
  - key: runner-mode-word-declared-twice
    status: closed
    finding: F2
    reason: "1381fb562 exports farmserve.RunnerMode, uses it in runCommands and defines runMode in cmd/lymfarm/main.go as farmserve.RunnerMode."
  - key: bare-config-key-names-in-gatecli-doc
    status: closed
    finding: F3
    reason: "fc3140161 names gate.tiers.<tier>.shared_build and gate.tiers.<tier>.memory_mb in full in the farm paragraph, and the current text of gatecli/doc.go keeps both."
  - key: refused-farm-redial-warns-every-time
    status: closed
    finding: F4
    reason: "a889be7d2 and faf4bf287 have hub.hold log Warn on a machine's first refusal while a farm is held and Debug on repeats, tracked in heldFarm.refused under h.mu."
---
