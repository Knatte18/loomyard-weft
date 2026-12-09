---
round: 1
focus:
  - "internal/landingshed/finalize.go configChangeNotice: the new skip drops a key whose base and parent are both absent, in every module and only on a beam landing. Settle whether that matches the Goal's 'Expected' (the beam pair's own keys, or more generally a key absent on both base and parent that only the beam's worktree set), and whether a non-beam landing keeps naming such keys."
  - "Same function: confirm a key absent on base and parent but set on the tip by a non-beam source, or a key the tip removes, is still handled as the old code handled it, and the base/parent absent test uses the right sentinel (configengine.AbsentValue) for each value."
  - "Rewritten configChangeNotice doc comment: check every claim against the code as it now stands, including the dropped sentences, and the repository's comment conventions."
  - "internal/landingshed/finalize_test.go new case: check it covers the changed path (a beam landing with new keys in beam.yaml and shuttle.yaml, and a still-named key in loom.yaml) and is not redundant with the existing beam.account case; apply the test-economy rules."
  - "cmd/lym/filelength_test.go ratchet: check the new finalize.go line count matches the file's actual length."
  - "Commit message: check its claims against the diff."
---

Small change in one function plus one test case and a ratchet number.
