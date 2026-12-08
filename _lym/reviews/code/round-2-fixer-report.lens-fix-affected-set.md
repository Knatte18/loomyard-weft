```yaml
lens: fix-affected-set
outcome: reported
```

Checking that the wait-description sites match the ruling: release.go, doc.go, mailbox.go, docs/overview.md, summary.md, the stencil and other draft-offer docs.

Unchecked findings: none. F1's set was every site that describes the offer wait. I re-searched it across the repo's Go and markdown files.

- **LOW**, `internal/autonomyengine/release.go:34`, the `pendingOffer` doc: "pendingOffer is an offer the module waits to mail until its entries have stood unchanged for offerQuietWindow."
  - Summary: this site describes the offer wait and the fix left it unchanged. It still says an offer goes out once its own entries stand the window. Under the fix, an offer that has stood the window is held until no waiting offer has changed for the window, or until one offer reaches `offerWaitCap`.
  - Evidence: the `dueOffers` doc says "Every unit is due once each has waited offerQuietWindow". `dueOffers` returns nil when `!quiet && !capped`, even for a unit whose own wait reached the window. The `offerQuietWindow` and `offerWaitCap` docs a few lines above it were rewritten.

Every other site the search found matches the ruling:
- release.go: the `offerQuietWindow` and `offerWaitCap` docs, the `offerDrafts` doc and the `dueOffers` doc.
- doc.go:61-64 and mailbox.go:24-26.
- docs/overview.md:2342-2346 and the summary.md Quiet window bullet and Tests paragraph.

The event reason at release.go:356, "its entries stood unchanged for the quiet window", is still true, since every unit `dueOffers` returns has its own wait of at least the window. The draft-offer stencil, autonomy-kind-triage.md, role-triage.md and board-policy.md do not describe the wait.

No throwaway repositories created.

Tool calls:
1. grep of every Go and md file for quiet-window and wait wording, to re-run F1's search over the whole repo; my context held only the files the review named.
2. grep of the draft-offer stencil for wait wording, and a list of the md files naming draft offers, to find doc sites the review did not name.
3. grep of the draft-offer lines in those md files (triage stencil, role-triage.md, board-policy.md), to check whether they describe the wait; my context did not hold them.
