## Goal

```markdown
A caller deploys to a farm-user machine over SSH only once it keeps a release to swap back to. keepServed keeps the farm's running release only when the caller holds that same release. So a caller whose release has moved past the farm's before it ever kept one still pushes its first release over the link, through the farm's own lym. The farm's offerRelease (lymnet/farmserve/offer.go) offers only a release newer than the caller's, so the caller cannot fetch the farm's older running release to keep. Add a way for the caller to fetch and keep the farm's running signed release, the manifest, signature and both parts, through the existing release fetch. Then the first deploy to such a farm also goes over the login with a swap back. Stay compatible with farms whose build does not answer the request.

The arbiter of run farm-release-swap-back left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Option (a): keep the link push for a caller that keeps no release yet, guarded by the farm-side probe and restore and already described in docs/gate-farm.md; keepServed keeps the farm's running release whenever the caller holds it, and option (b) needs an offer the farm never sends to a newer caller.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F3 (class decision, severity LOW, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-c7272e -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run farm-release-swa-followup-73d2f5: Option (a) - accept the repeated fetch of the running release while another hub holds the peer's deploy lock, bounded by that hub's deploy and check; keep keepFetched taking the lock without waiting, and add no doc change, since the keepFetched and keepRunning docs already state the behaviour.
<!-- /lym:ruling arbiter-r1-c7272e -->
