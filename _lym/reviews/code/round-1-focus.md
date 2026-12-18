---
round: 1
focus:
  - "lymnet/farmserve/sharedrelease.go and serve.go: does the farm-user server now follow a shared verified-release directory under PATTERN-lym-release, and is the follow loop started in farm-user mode (opts.OwnUser != nil) without breaking the existing non-farm-user path?"
  - "lymnet/lymrelease/share.go and share_test.go: how is the verified release published to the directory the farm user can read (permissions, atomic replace, verification before publish), and does the reader re-verify rather than trust the directory?"
  - "lymnet/farmserve/peerservice.go, installedrelease.go, update.go, push.go: do the changed call sites stay consistent with each other on which release wins (caller push vs shared release), and is any call site of the old behavior missed?"
  - "lymnet/netdirs, lymnet/peerengine (dirs.go, setup.go, setuprecord.go, peerengine_test.go): is the new shared directory created and recorded consistently by peer setup, and does the changed test still check what it says?"
  - "docs/gate-farm.md, farmserve/doc.go, lymrelease/doc.go, pattern/PATTERN-lym-release.md: do the docs and the declared PATTERN change match what the code does, and is the F3 gap statement in gate-farm.md updated accurately?"
  - "sharedrelease_integration_linux_test.go: does the test exercise the changed path (farm user following the shared release) and is its cost justified under test economy?"
  - "Scope against the answer key: the goal also names tools/deploy as not providing a readable release directory; does the diff make the deploy path actually publish into the shared directory, or is a publisher missing?"
---

Seed focus for round 1, drawn from the goal in the decision record (its other sections are empty) and the changed-file list.
