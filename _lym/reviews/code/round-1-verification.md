---
round: 1
entries:
  - key: readopt-remake-no-origin-branch
    status: closed
    finding: F1
    reason: "4309aa88f and bb89d6edc: hubReadoptSeams passes reviewedBranch as OriginBranch, and readBranches in fabricengine/add.go skips the AdoptOnly lookup when OriginBranch is set; broadflows_test covers the refusal."
  - key: isreview-false-after-pair-and-board-gone
    status: closed
    finding: F2
    reason: "shedrun/reviewrecord.go writes and reads a review record, review.go recordReviewedBranch writes it from wire.go before the add, and pairteardown.IsReview reads it as a third source; the flow test covers the done-run clear."
  - key: review-flow-test-handwrites-board
    status: closed
    finding: F3
    reason: "review_integration_test.go now files the entry through boardengine.OpenHub, UpsertTask and SetStatus with RunStatus, with no writeHubBoard call."
  - key: headof-test-handwritten-github
    status: closed
    finding: F4
    reason: "089822207: head_test.go unmarshals four recordings under internal/reviewtask/testdata, and the README there names the command, the date and the API version."
  - key: tasklabel-duplicate-constant
    status: closed
    finding: F5
    reason: "e1b0802d4: the taskLabel constant is gone and file.go uses boardengine.LabelResearch."
---
