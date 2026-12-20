# Wait for a deploy's release on farm calls instead of failing them

A production deploy installs the new `lym` on the hub at once, but signs its release only after the release key's call passes.
For those minutes every farm peer runs the older build and reports that it lacks only this machine's release.
Under a farm host, every other test call then failed after the 30-second redial grace,
with no failing test, and the work that made the call stalled until someone ran it again.

Such a refusal now has `farmcore.ReleaseWait`, 30 minutes from when the peer's cause was set, as its grace.
A call with no local candidate waits for the release.
The peer then updates and takes the run.
Past the bound the call fails as before.
Its cause then adds that no release came within the bound, that the deploy which installed this `lym` stopped before signing,
and that a production deploy here whose release call passes signs it.

## Design decisions

- The longer grace applies only where the listener marks the peer's one lack as this machine's own unsigned release.
  That mark is set only on a production machine that signs releases and holds none of its installed build, which is the window a deploy is in.
  A machine with no release key, or a peer down for any other cause, fails as before.
- The release key's own call keeps the redial grace.
  The release it would wait for is signed only once that call passes, so it must never wait on it;
  it keeps running on this machine while every peer lacks only that release.
- The bound is measured from the peer's down-since time, the moment the listener on the new build first saw the old farm,
  so a deploy that failed or was abandoned surfaces within the bound, not never.
- The rule sits in `internal/gatecli`'s route reading, beside the other grace choices; `lymnet/farmcore` holds only the bound.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
