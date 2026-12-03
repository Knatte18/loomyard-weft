---
round: 2
focus:
  - "internal/loomcli/start.go and internal/loomcli/bootstrap_test.go: does a test pin that the handshake deadline refusal carries the kind `driver_starting`, and would dropping or renaming the kind fail it?"
  - "internal/battenshed/innerrun.go, Call: does every return after the spawn, the `ErrChildDriverStarting` yield included, treat a cancelled context the same way, and do the doc comments on Call and on InnerRunDeps.Spawn in internal/battenshed/deps.go match a respawn that can start a second driver while one lives without its lock?"
  - "internal/battenshed/innerrun_test.go: after any merge of the late-driver test into TestInnerRun_SpawnsUntilASpawnIsConfirmed, does a case still fail on the code without the yield branch for `ErrChildDriverStarting`?"
---

Round 1 left seven findings open; the focus asks the reviewer to read the text and tests as they now stand.
