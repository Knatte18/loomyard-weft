---
round: 2
focus:
  - "internal/fabricengine/runners.go `runEnv` and `runLymDirMove` in internal/fabricengine/anchorchange.go: does any registry runner take verb-specific input (a push branch, a rejection retry, the pair push's side, an anchor change's look errors) from the env rather than from a field of the action the core emits, against the record's rule that an action carries every input its runner needs?"
  - "internal/gitrepo/refcreate.go `UpdateRef` and its caller `KeepHeldRecords` in internal/fabricengine/landing.go: does gitrepo expose a method that overwrites an arbitrary ref, against the record's rule that gitrepo gains no destructive method, and does the destructive guard see it?"
  - "internal/fabricengine/broadguards_test.go `TestDestructionGate_RefusesOrActsPerCheck`: does a test drive a dirty tracked path that a tracked-on act (`ResetParentToOrigin` or `DropLocal`) rewrites, and assert the dirtiness refusal with the work kept?"
  - "internal/fabricengine/runners.go `runTag` and the replay's set-aside tag: does an engine test assert the tag exists and points at an ended run's local commit after a replay's reset?"
  - "internal/fabricengine/pull.go `weftEndedByOrigin` and cmd/lym/remoterefslock_test.go: does every repository open and every tracking-ref fetch in the engine pass through the reader and the remote-refs lock guard, including a function value passed as an opener and a fetch taken through `FetchUnderHeldRemoteRefs`?"
---

The focus entries name where the previous round's gating findings lived; each question is settled from the diff as it stands.
