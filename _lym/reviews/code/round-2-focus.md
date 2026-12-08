---
round: 2
focus:
  - "In internal/autonomyengine/release_test.go, TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull: after the step that deletes the level of draft lone and restores it, does the test advance the clock past the offer quiet window before reading the mail, so a regression that re-offers lone after a fresh wait would show in the mail?"
  - "In internal/autonomyengine/module_quiet_test.go, TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer: does the guard on mail bodies match both a one-draft offer line ('[autonomy] draft-offer <slug>: ...') and a batched offer line naming no slug ('[autonomy] draft-offer: ...'), so a broken mail-time recheck in offer in internal/autonomyengine/release.go fails the test?"
  - "In contracts/stencils/autonomy/autonomy-kind-draft-offer.md, does the ordering rule still order two drafts that share a module label when both are listed in the same batched offer, as it did when each offer named one draft?"
---
