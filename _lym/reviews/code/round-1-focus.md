---
round: 1
focus:
  - "Doc comment of TestRemove_UnreachableOriginFailsClosed: the amended board entry's Idea says the worktrees are removed and the branches stay, while the new comment names the local archive tag instead of the branches. Settle what Remove leaves of both branches with an unreachable origin, what the test body asserts, and whether the comment (and the change description's account of it) meets the entry."
  - "New row AnUnreachableOriginFailsTheOwedTagPushWithItsTransportError: trace which return path of pushOwedTagsByRule it executes (the runRule error through archiveReadError, run.failed, or the ReadFailures loop), whether that is the failed origin read the entry means, and whether the row would fail if that path dropped the read's error from the chain."
  - "Same row's assertion: the entry says to assert with errors.Is, and the row uses gitexec.IsTransportFailure. Settle whether this pins the transport error chain at least as tightly as the entry asks, and whether the change description's reason for the difference holds."
  - "Change description claims against the code: in particular that every return path of pushOwedTagsByRule wraps the read's error with %w, and that the sibling row AnUnreachableOriginNamesTheArchiveTag checks the same way."
  - "Fit and economy of the new row and PushOwedTagsForTest: whether an existing test already covers this error chain, whether the row belongs under TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock given that test's name and doc comment, and whether the new export and its comment follow the conventions of export_test.go."
---

Seed focus for round 1, drawn from the diff over the review range, the change description and the decision record.
