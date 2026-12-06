---
round: 2
focus:
  - "internal/loomcli/raddlecontext.go raddleBoardContext: when a run in flight's changed paths cannot be read, is the failure logged and is the behaviour of depends-missing for that run documented? Settle whether any read failure is discarded silently."
  - "internal/boardengine/raddlestore.go checkMergeKeepsDecisionIDs and TestMergeKeepsFiledDecisionIDs: does a row pin each branch that decides whether a merge loses a decision id, including a holder the same merge also removes?"
  - "internal/raddleparser/check.go partSizes and missingDependencies: does Raddle-File refuse a previously approved proposal on a check it should skip while filing, and does depends-missing follow the board's own depends_on edges?"
---

Focus names where to look; the whole range is still reviewed.
