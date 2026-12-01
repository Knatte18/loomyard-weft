---
round: 2
focus:
  - "internal/loomcli/parentpush_integration_test.go, TestParentPush: check whether any subtest replaces a seam of deps.Parent with a function that answers in place of the real board module, and whether each failure the tests need is provoked through state the real module reads."
  - "internal/loomcli/parentpush_integration_test.go, TestParentPush: check whether a test fails when settleParent (internal/runpusher/parent.go) returns nil in place of the unsettled failures as owed after the push."
  - "internal/runpusher/parent.go pushParent, the skip of an unsettled landing whose tip origin holds: check whether a test fails when the skip is removed while origin's branch is ahead of that tip."
  - "internal/runpusher/parentseams.go DoneWrite and landingSettled: check whether a test covers a SetStatusPushed error other than ErrTaskNotFound surfacing, and a RecordLanding for a done run whose tip origin lacks."
  - "internal/runpusher/parent.go SettleRefused: check what it returns after clearRecordedGap cleared the refusal, and what its caller settleIfRefused in internal/beamcli/dobbydeps.go logs for that return."
---
