# Keep a farm's running release the caller does not hold

A caller deploys to a farm-user machine over SSH only once it keeps a release to swap back to.
`keepServed` keeps the farm's running release only when the caller holds that same release.
A caller whose release had moved past the farm's before it kept one therefore pushed its first release over the link.
The farm's `offerRelease` offers only a release newer than the caller's, so the caller could not fetch the older running release to keep.

## What changes

- The caller can now fetch the farm's running release unoffered, through the existing release fetch.
  `farmserve.sendRelease` sends the caller a `FrameReleaseOffer` of the running release ahead of the parts
  when that release was not offered to it, so the caller gets the signed manifest with the plugin tar and the lym.
  The connection records the serial last offered in a new `offered` field.
- When a caller holds a release newer than the one the farm runs, keeps none, and reaches the peer through `Options.Deploys`,
  `report` calls the new `fetchToKeep` before `deployRelease`.
  It fetches the running release, which `keepRunning` and `keepFetched` then keep.
  The release must verify against the caller's trusted key, carry the serial the farm reported, and have parts that match its manifest.
  The new `lymrelease.CheckParts` does the part check without installing.
- Once the fetch ends, the caller closes the farm's connection, so the farm's next Hello deploys over the login with a swap back.
- `deploy.keep` now takes the lym and plugin tar paths, so it keeps a fetched release as well as a held one.
- The fetch runs through the existing offer queue (`takeInTurn`), so one hub takes one release transfer at a time.
  A waiting keep and a waiting offer of the same farm no longer replace each other.

## Compatibility

A farm of an earlier build sends the parts without a signed manifest.
The fetch then ends with `errNoSignedRelease`, the listener marks `fetchFailed` on its deploy link,
and its releases go over the link as before.
The same happens when the login serves no install, when the fetch fails otherwise, or when the key or parts do not check.
A fetch whose request never reached the farm because the connection broke marks nothing, so the next Hello tries again.
`docs/gate-farm.md` and the package docs describe the new path and the fallback.

## Design decisions

- The farm sends the offer from `sendRelease` itself, rather than the caller asking for a new frame,
  so no `ProtocolVersion` bump is needed and an older farm degrades to the link push.
- While another hub holds the peer's deploy lock, `keepFetched` does not wait for it.
  A fetch then keeps nothing, and the next Hello fetches the running release again.
  This costs a repeated fetch bounded by the other hub's deploy and check.

## To check by hand

- `keepFetched` takes the peer's deploy lock without waiting (`lymnet/farmlisten/deploy.go`).
  While another hub holds it, each Hello of the farm repeats the fetch of the running release.
  Confirm that cost is acceptable for a deploy that runs long.
- The new fetch has no test against a real farm of an earlier build.
  The fallback to the link push is covered only by the unit tests in `lymnet/farmlisten/deploy_test.go`.

## Merge danger

**Door:** two-way
**Blast radius:** farmlisten
