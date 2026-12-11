---
round: 2
ledger:
  - key: raddle-filed-drafts-still-offered
    rounds: [1]
    status: resolved
  - key: steps-warning-arrives-after-release
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: parked-part-filed-draft
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: beam-resume-releases-redrafted-part
    rounds: [1]
    status: resolved
  - key: release-parts-seam-not-required
    rounds: [1]
    status: resolved
---

Round 1 raised five findings, and the only gating one was `raddle-filed-drafts-still-offered`.
Round 2 resolved it: `offerDrafts` now reads the raddle store, and `planOffers` drops the drafts it lists.
Round 2 also resolved `beam-resume-releases-redrafted-part`, which a hash mark on `PartsReleasedHash` fixes, and `release-parts-seam-not-required`, which adding ReleaseParts to the requireSeam list fixes.

Two keys stay open, and neither has a gating class:

- `steps-warning-arrives-after-release` is now a consistency finding.
  Ruling arbiter-r1-34b548 kept the release in the filing write.
  The comment at `internal/loomcli/raddlewiring.go:249-250` still says the parent is told before the runs start.
  The fix rewrites that comment.
- `parked-part-filed-draft` is a decision.
  Ruling arbiter-r1-772b50 accepts that a parked part stays draft, and it still needs an Added after Discussion entry from the parent.
