---
round: 3
focus:
  - "internal/autonomyengine/release.go, offerDrafts: does every planned, not-yet-offered draft fall due together once the latest pending Since among them is offerQuietWindow old, and, once any one has waited offerWaitCap (three windows), does each whose own wait has reached the window go out while the rest keep waiting? Check the edges: a draft offered earlier, a parked or unplanned draft, and a pending entry whose Since moves on rewrite."
  - "internal/autonomyengine/release_test.go, TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull: do the staggered-drafts step and the cap step fail if the latest-Since rule or the cap is removed, and does the first offer now list draft, blocked and lone together?"
  - "The wait sentences of internal/autonomyengine/doc.go, the Tick doc in internal/autonomyengine/mailbox.go, the offerDrafts doc, docs/overview.md and _lym/landing/summary.md: does each describe the shared fall-due rule and the cap as the code now runs them?"
---

One key stays open: the ruled batching rule for draft offers and its wait cap.
