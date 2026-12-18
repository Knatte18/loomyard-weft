# Keep a farm's running release before the first deploy over SSH

A caller deploys its release to a farm-user machine over SSH only once it keeps a release to swap back to.
Until now it kept one only when it held the same release the farm ran.
A caller whose release had moved past the farm's before it kept one therefore pushed its first release over the link,
through the farm's own `lym`, with no swap back.
The farm offers only a release newer than the caller's, so the caller had no way to fetch the farm's older one.

The caller now fetches the farm's running release itself and keeps it, after which the deploy goes over the login.

- **Farm side (`lymnet/farmserve`).**
  A fetch of the running release that the connection never offered is answered with that release's `ReleaseOffer` ahead of the chunks,
  so the caller gets the signed manifest beside the plugin tar and `lym`.
  An offered fetch is answered as before.
- **Caller side (`lymnet/farmlisten`).**
  When a deploy link keeps no release, the login serves the install, the farm runs a release and this machine's release is newer,
  the listener sends a `ReleaseFetch` for the farm's running serial instead of pushing.
  The offer that comes back is taken as the fetch's signed manifest, not as an offer to install.
  The release must verify against the key this machine trusts and its parts must match the manifest (new `lymrelease.CheckParts`).
  It is then kept under the peer's deploy lock, and the listener closes the farm's connection.
  The farm's next connection then deploys over SSH.
- **Older farms.**
  A farm of an earlier build answers the fetch with the chunks alone.
  The first chunk arriving before any signed manifest ends the fetch, and the listener closes the connection.
  Any other failed fetch does the same while the farm stays connected.
  For the rest of that listener's life the peer's releases go over the link as before.
  No frozen message changes shape and `ProtocolVersion` stays, since only the farm's answer to a frame it already serves changes.

Design decisions:

- The fetch uses the existing offer, fetch and chunk frames instead of a new field or frame.
  An older farm then sends the parts it always sent, and the caller recognises it by the missing manifest.
- The fetch runs in the same queue as release offers, so it never shares the listener's single fetch slot with an install.
- A keep that finds the deploy lock held by another hub keeps nothing and does not count as failed.
  The next connection tries again or finds that hub's kept release.

Tests: a new fast table test in `lymnet/farmlisten/deploy_test.go` covers both farm answers with a fake farm end.
A farm that sends its signed release has it kept; one that sends the parts alone is pushed the caller's release over the link on its next connection.
The release route test in `internal/farmlive` gains a closing step with a real farm server.
A listener with an empty deploy directory, holding release 60 against the farm's 30, keeps 30, deploys 60 over the login, and then keeps 60.
These tests were written but not run before hand-off.

## Merge danger

**Door:** two-way
**Blast radius:** farm
