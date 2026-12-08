```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1 change set agrees with its surrounding text, and find any twin left unchanged.

**[LOW] `pendingOffer` doc still says an offer waits only on its own entries.** `internal/autonomyengine/release.go:34`, beside the changed constants.
- Changed text: `offerQuietWindow` and `offerWaitCap` (release.go:25-32), and the `offerDrafts` and `dueOffers` docs.
- What is wrong: the doc reads "pendingOffer is an offer the module waits to mail until its entries have stood unchanged for offerQuietWindow."
- Under the new rule, an offer whose own entries have stood the window still waits until no other waiting offer has changed for the window, or until one offer reaches `offerWaitCap`. The doc gives the old rule the fix replaced.
- Evidence: `dueOffers` returns nil when `!quiet && !capped` (release.go:~296), even though this unit's own wait has reached the window.

**[LOW] `relayRecord.Pending` field doc is the same stale twin.** `internal/autonomyengine/relay.go:58`.
- What is wrong: it reads "Pending maps the slug of each draft offer that waits for its entries to stand unchanged to what it waits on." It describes the per-offer wait the ruling replaced.
- Evidence: the same `dueOffers` branch.

Nothing else is out of step:
- The docs the fix changed agree with `dueOffers`: doc.go:61-64, mailbox.go:24-26, docs/overview.md:2342-2346, and the Quiet window bullet and Tests paragraph in _lym/landing/summary.md.
- The `offer` record reason "its entries stood unchanged for the quiet window" (release.go:356) still holds at the cap, since a unit is due only once its own wait has reached the window.
- No kind stencil under `contracts` describes the wait, so it has no twin to update.

Tool calls:
- One grep across contracts/docs/internal/_lym/landing for "quiet window", "stood unchanged", "stand unchanged" and `offerQuietWindow`, plus a read of release.go:28-40. My context did not have the wait wording in the other files or the `pendingOffer` doc as it stands now.

No throwaway repositories created.
