# autonomy: send one late, batched draft offer instead of one per write

At `full`, the autonomy module offered the orch each releasable draft as soon as a tick saw it,
and again after every write that changed the draft's entries.
In one triage the orch promoted eight notes to drafts, set their profiles, chained two with `set-deps` and released all eight within about two minutes.
That produced fifteen `draft-offer` mails, two or three per task, and all of them were stale by the time they arrived.

Draft offers now wait for a quiet window and go out batched:

- **Quiet window.**
  A draft the module has not offered for its entries as they stand waits in a new `pending_offers` map of the relay record.
  The map holds the draft's fingerprint and the start of its wait.
  A write that changes the fingerprint restarts the draft's wait and mails nothing.
  Every waiting offer falls due together once each has waited `offerQuietWindow` (10 minutes).
  A draft the orch edits or releases within the window therefore gets one offer or none,
  and drafts written minutes apart go out together.
- **Wait cap.**
  Once one waiting offer has waited `offerWaitCap` (three windows), every waiting offer whose own wait has reached the window goes out.
  A draft edited without end therefore holds back no other.
- **One forward per tick.**
  Every offer due at one tick goes out as a single `draft-offer` item whose forward file holds one line per draft.
  An offer of one draft keeps the `[autonomy] draft-offer <slug>:` line.
  An offer of several reads `[autonomy] draft-offer:` and names no slug or run, so a run's teardown does not drop it.
  The module records a hub event for each draft in a batched offer.
- **Recheck at send.**
  The board is read again as the offer is mailed.
  A draft no longer in draft is left out of the batch, and the rest still go out, where before the whole offer was dropped.
- **Record upkeep.**
  A waiting offer leaves the record once its slug names no draft task or project with draft members.
  A park on the draft, or on a draft member of a project, drops its wait, so an unpark starts the wait afresh.
  A draft that stops qualifying for a tick, such as on a failed level read, keeps its wait.
  That wait counts toward the cap.

`dispatch` is split so the offer path calls the new `send` with the orch instruction directly.
`offerDrafts` takes the tick's `now` in place of a context.
The `draft-offer` stencil now covers an offer of several drafts.
It tells the orch to judge each draft on its own,
and to order two drafts that share a module label whether they come from this offer or another.
`doc.go`, the `Tick` doc and `docs/overview.md` describe the window, the cap and the batching.

The module's other kinds (run-watch, report, intake) are unchanged.

`TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` now drives the module with explicit tick times.
It covers a write restarting the window, drafts with staggered waits batched into one offer,
a project whose own level turns `full` later joining the same batch,
a draft edited every few minutes holding another back only until the cap, and a single-draft offer naming its slug.
`TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer` now starts its waits one window back,
so the recheck at send is what keeps the released drafts out.

## To check by hand

- Confirm in `dueOffers` (`internal/autonomyengine/release.go`) that the batch takes every waiting draft once none has changed for the window,
  not only the drafts whose waits happen to end at the same tick.
- Decide whether a wait kept through a spell when the draft did not qualify should count toward the cap.
  As written it does, so such a draft can set off the cap early and release other drafts that have stood only one window.
- No live run has shown the new pacing.
  After merging, watch the orch's mail through one triage that writes several drafts.
  Expect one `draft-offer` line about ten minutes after the last write, not one per write.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
