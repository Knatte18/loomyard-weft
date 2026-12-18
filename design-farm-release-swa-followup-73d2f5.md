# Keep a farm's running release the caller does not hold

`farm-release-swa-followup-73d2f5` · Task · enhancement, farm, deploy

Depends on: [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md), [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md), [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md)

A caller deploys to a farm-user machine over SSH only once it keeps a release to swap back to. keepServed keeps the farm's running release only when the caller holds that same release. So a caller whose release has moved past the farm's before it ever kept one still pushes its first release over the link, through the farm's own lym. The farm's offerRelease (lymnet/farmserve/offer.go) offers only a release newer than the caller's, so the caller cannot fetch the farm's older running release to keep. Add a way for the caller to fetch and keep the farm's running signed release, the manifest, signature and both parts, through the existing release fetch. Then the first deploy to such a farm also goes over the login with a swap back. Stay compatible with farms whose build does not answer the request.

The arbiter of run farm-release-swap-back left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Option (a): keep the link push for a caller that keeps no release yet, guarded by the farm-side probe and restore and already described in docs/gate-farm.md; keepServed keeps the farm's running release whenever the caller holds it, and option (b) needs an offer the farm never sends to a newer caller.
