---
round: 3
focus:
  - "internal/fabricengine/broadsync_test.go: does the push test register or define any hand-written stand-in for a seam another module fills in production, such as a `RunLedger` passed to `fabricengine.RegisterBoltReplayer`? PATTERN-test-stand-ins forbids a fake of the module that fills the seam."
  - "internal/fabricengine/broadsync_test.go, TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection: does a row cover the auth class that `PushPairAnchored` produces (`gitrepo.ErrPushAuthRefused` mapped to `OutcomeAuthRefused`, classed `PushFailureAuth`), and do its assertions hold on origin's refs and the local HEAD?"
  - "internal/fabricengine/add.go, scratchlink.go, anchormove.go, revert.go, remove.go: does any production comment still claim a test sets or uses a seam that no test in the repository sets?"
  - "_lym/landing/summary.md: does its list of rejection classes match the rows the push test holds, and does it name where the gone class is held?"
---

Round 3 checks that the stand-in is gone and that the remaining round 2 findings are fixed.
