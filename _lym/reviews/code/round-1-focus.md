---
round: 1
focus:
  - "internal/fabricengine/destroy.go, internal/fabriccore/seedpush.go: does the moved seed-push outcome (SeedPushMayHaveLanded, JudgeUnansweredSeedPush) decide the same cases as the removed engine code, including the lease answer and listed tip inputs, and does withdrawing an unanswered seed push still keep the archive-tag-before-teardown and push-order guards?"
  - "internal/fabricengine/originreconcile.go, originreconcilemoves.go, internal/fabriccore/origintargets.go: does origin target selection keep the same branches and the no-pair refusal with its way forward, and does the stopped-branch way forward (BranchStopReads) read every fact the old branchStopWayForward needed?"
  - "internal/fabricengine/junction.go, scratchlink.go, internal/fabriccore/excludelines.go: does the sibling census still keep shared exclude lines in every case the old code kept them, including a sibling whose link facts are unreadable, and is the engine reading the facts without deciding?"
  - "internal/fabricengine/reconcile.go, internal/fabriccore/reconcile.go, health.go: do the marker settling, warp binding comparison over raw URLs and junction verdict give the same verdicts as before, and does the migrated marker field read the way the old sweep did?"
  - "internal/fabricengine/recordsgit.go, remove.go, internal/fabriccore/weftpathspec.go, removal.go: does the keep-or-drop pathspec filter stage the same records paths, and does the sibling-dirty refusal still refuse at the same moment with a way forward?"
  - "Scope against D5 and D9: does any engine file still decide one of the listed rules, does any refusal's wording or way forward still live in the engine, and is any exported name or signature of internal/fabricengine changed?"
  - "D8: which refusals, error types and sentinels, locks (the remote-refs lock) and mutation record entries could the changed git call order or count alter?"
  - "Comments and doc.go in internal/fabriccore and internal/fabricengine: do they follow the repository's conventions and avoid naming the tooling that wrote the change?"
  - "Test economy in the new fabriccore tests and the changed reconcile_test.go: duplicates of existing coverage, tautological expectations computed by the code under test, and any assertion the diff loosened."
---

Seed focus for round 1 over the single commit range `cbc061bc7..HEAD`.
The answer key is the decision record alone, so D5, D8 and D9 and the acceptance criteria are the measuring stick.
