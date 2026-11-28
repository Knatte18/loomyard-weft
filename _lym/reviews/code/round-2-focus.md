---
round: 2
focus:
  - "In internal/pairteardown/handover.go, read the doc comment of HandOverOwnedElsewhere against what the code forwards: which pushes and notices do RunPush.BackoffSleep and RunPush.Notifier each reach, given that HandOver builds a fabricengine.HandOverRequest and that archiveOwnerTip in internal/fabricengine/ownerarchive.go pushes the owner archive tags?"
  - "In internal/pairteardown/handover_integration_test.go, does a row of TestHandOverOwnedElsewhere pin that a failed push's notice reaches RunPush.Notifier, which PushRun sets on SyncOptions, and does the asserted push failure fall under a class that recordPushFailure mails?"
  - "Which rows observe the injected seams rather than only pass them: OwnerRequest.BackoffSleep (internal/boardengine/ownerset_integration_test.go), Config.BackoffSleep for Board.SetStatusPushed (internal/boardengine/statuspushed_integration_test.go), the BackoffSleep of HandOverOwnedElsewhere, and the Notifier of the takeover pass in internal/pairteardown/handover.go? Where a row now asserts a delay schedule or a notice, is the expected value independent of the code under test?"
  - "Read the Blast radius line and the two-way or one-way call under ## Merge danger in _lym/landing/summary.md against the whole range, including boardengine's SetOwners and Board.SetStatusPushed, fabricengine's hand-over notice and the hand-over callers in battencli, beamcli and loomcli."
---

These point at the areas the range changed that are still to be settled by a fresh read.
