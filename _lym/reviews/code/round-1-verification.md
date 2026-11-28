---
round: 1
entries:
  - key: core-repeats-engine-named-literals
    status: closed
    finding: F1
    reason: "174d465e1 fills PushBoardFacts.DiscardWorkFlag from DiscardWorkFlag, builds the way forward from it and drops the refs/remotes/origin/ Ref from the ref delete; baf29bad6 documents that"
  - key: boardengine-tests-restate-shared-support
    status: closed
    finding: F2
    reason: "b57d0d3af adds fabrickit.EntryOf and BranchOf, used by both packages' tests, and declares boardengine's entry builder, publishBoard, reconcileHub and hub builder once, inlining pushreplay's newHub"
  - key: scripted-teardown-seam-in-test
    status: closed
    finding: F3
    reason: "b57d0d3af builds the PairMayBeAbsent seams from teardownRecorder over the real seams, replaces only OwnerOf and fails on any recorded call"
  - key: handwritten-parent-lookup-in-test
    status: closed
    finding: F4
    reason: "b57d0d3af makes ownerOf read hubgeom.ParentOf, and the beam-member row adds the task pair under the beam pair through hubforge.AddPairWith"
  - key: fabric-test-code-does-not-shrink
    status: closed
    finding: F5
    reason: "b57d0d3af cuts candidates a-d and lists each cut with its holder; git diff --numstat 52fb9a654..HEAD over fabric's three test sets gives +2171 -2502, net -331"
---
