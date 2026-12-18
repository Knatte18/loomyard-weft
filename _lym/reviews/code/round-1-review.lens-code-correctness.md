```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each changed function and branch with a concrete case.

**Per function or branch: the case I ran, and whether it is correct**
- `report` → `fetchToKeep` (update.go:194): farm runs 30, caller holds 60, no kept release, login not marked unusable. It marks the farm down, queues the keep and returns true, so no Provision is sent. Correct. With running 0 it returns false and the push goes over the link. Correct.
- `fetchToKeep` skips (deploy.go:301-318): a kept release exists → false, then `deployRelease`. `unusable` set → false, push over the link. `fetchFailed` set → false, push over the link. Failed or pending serials are already excluded by `report`'s outer condition. Correct.
- `takeInTurn` / `claimOffer` / `nextOffer` (release.go:89-186): a keep and an offer of the same farm both wait and stay apart by kind. The keep runs first and closes the connection, then `nextOffer` drops the offer because its farm is lost. A second keep of the same farm replaces the first. Correct.
- `keepRunning`, success (deploy.go:325-360): it keeps 30 and closes the connection. On the next Hello `keptSerial` finds 30, so `deployRelease` deploys over the login. Correct.
- `keepRunning`, lock held by another hub: `keepFetched` returns nil, the connection closes, and `fetchFailed` stays unset. The next Hello fetches the whole release again and reconnects. This repeats on every Hello for as long as the other hub holds the lock (finding 2).
- `keepRunning`, kept serial already as new under the lock: returns nil and closes. On the next Hello a kept release is found. Correct.
- `keepRunning`, Verify fails, serial differs, or `CheckParts` fails: `fetchFailed` is set, the connection closes, and the next Hello pushes over the link. Correct as documented.
- `keepRunning`, local failure (temp dir, spool or `MkdirAll`): `fetchFailed` is set and the listener pushes over the link for the rest of its life. This matches the doc ("could not fetch one"), so not a finding.
- `keepRunning`, connection lost while waiting: `awaitParts` returns on `held.lost`, the non-blocking select sees it, and `fetchFailed` is not set. Correct.
- `keepRunning`, `sendMessage` of the fetch fails (awaitParts, release.go:224): this error comes back before `drop` closes `held.lost` (accept.go:401 runs after the read loop ends). The non-blocking check can then miss the loss and set `fetchFailed` wrongly (finding 3).
- `keepRunning`, farm answers nothing: after `ReleaseFetchBound` (10 min) `fetchFailed` is set and the connection closes. During that time the hub-wide offer claim is held, the same as for `takeOffer` before. Correct, nothing new.
- `keepRunning`, hub shutdown: `d.lock` with wait false does not block. The farm stays held, so `fetchFailed` is set, which is moot at shutdown. Correct.
- `signKeep` + `sign`, farm of this build: offer, then chunks, on one goroutine (offer.go:64-71). `control` handles frames in order, so the manifest is taken before the first chunk. Correct.
- `signKeep`, offer whose JSON does not decode: returns false and the frame falls through to `h.offers.Go(offer)`, which logs it. The chunks then end the fetch with `errNoSignedRelease`. Correct.
- `signKeep`, another offer of the same farm arriving before the fetch's answer (farm stored release 70 &gt; 60 and re-offers it): it is taken as the keep's manifest. The real offer of 30 then reaches `h.offers.Go` as an install offer. `keepFetched` fails with the serial mismatch, so `fetchFailed` is set (finding 1).
- `add`, keeping fetch with no manifest, older farm: the first chunk ends the fetch with `errNoSignedRelease` and later chunks are dropped because `ended` is set. The farm stays connected, so `fetchFailed` is set, the connection closes, and the next Hello pushes over the link. Correct.
- `keepFetched`, Verify uses `ThisPlatform()`: correct, because the caller deploys its own platform's release to that machine.
- `CheckParts` (install.go:677): lym hash mismatch → error. Bad tree hash → error, and the extracted directory is removed by the defer. A `tempdir.Make` failure → error. Correct.
- `keep` with the new signature (deploy.go:177): callers in `keepServed`, `checkDeploy` and `keepFetched` pass `heldParts` or the spooled parts. The spool is discarded only after `keep` has copied, because the defer runs after `keepFetched` returns. Correct.
- farmserve `offerRelease` sets `offered` (offer.go:34): this is set before the asynchronous send. Correct.
- farmserve `sendRelease`, unoffered running fetch: `offered` is 0 or another serial, so the offer goes ahead of the chunks in one goroutine. Correct.
- farmserve `sendRelease`, offered fetch: no extra offer. Correct.
- farmserve `sendRelease`, `offered` overwritten by a re-offer of a newer stored release before the caller's fetch of the earlier offer: the fetch gets an extra offer, which the caller (`takeOffer`, not keeping) queues as a fresh offer. It decides on it again and gets DecisionCurrent or reinstalls. This is harmless.

**Findings**

1. LOW, design. A foreign offer that arrives before the fetch's answer is taken as the keep's signed manifest. That fails the keep and makes this listener push over the link for the rest of its life.
   - Location: lymnet/farmlisten/release.go:282-294 (`signKeep`) with deploy.go:223-225.
   - Evidence: `signKeep` takes any `FrameReleaseOffer` from the farm while the keeping fetch has no manifest. farmserve re-offers each stored release to every connected caller that holds an older serial (farmserve doc.go "When the farm stores a release, it offers it again"; connection.go:285 and 371).
   - Effect: `keepFetched` returns "the farm sent release %d for its running %d" and `keepRunning` sets `fetchFailed` permanently. The newer offer is swallowed instead of taken.
   - Fix: in `signKeep`/`sign`, accept only an offer whose manifest serial is the fetched `running` serial, and let any other offer through to `h.offers`.

2. LOW, design. A keep that finds the deploy lock held by another hub returns nil and closes the connection. Every following Hello then fetches the whole release again and closes again, until that hub releases the lock.
   - Location: lymnet/farmlisten/deploy.go:234-238 (`keepFetched`) and 325-360 (`keepRunning`).
   - Evidence: `lock, locked, err := d.lock(h.deployCtx, false); if err != nil || !locked { return err }`. The deferred `held.conn.Close()` always runs, and `fetchFailed` stays unset, so `fetchToKeep` starts the fetch again on the next Hello.
   - Effect: a full plugin-tar and lym transfer plus a reconnect per Hello, for the length of the other hub's install and check. The change description treats this as intended ("The next connection tries again"), but the cost is unbounded per reconnect.
   - Fix: check the lock (or a pending record) before fetching, or leave the farm connected without fetching again while another hub's deploy holds it.

3. LOW, design. When the fetch request cannot be sent because the connection broke, the loss is misreported as a failed fetch. `fetchFailed` is then set wrongly.
   - Location: lymnet/farmlisten/deploy.go:347-359 (`keepRunning`), with release.go:224.
   - Evidence: `awaitParts` returns "ask for the release" on a `sendMessage` error without waiting for `held.lost`. `held.lost` is closed only in `drop` (accept.go:401), after the read loop ends. `keepRunning`'s non-blocking `select` on `held.lost` can run first.
   - Effect: one dropped connection at the wrong moment makes the listener push over the link for its life instead of keeping and deploying over SSH.
   - Fix: treat a send error of the fetch as a lost connection (do not set `fetchFailed`), or wait briefly on `held.lost` before judging.

No throwaway repositories created.

Tool calls:
- grep of accept.go for `lost` and of deploy.go for `closeFarm`: to see when `held.lost` closes relative to a connection error; my context did not show the drop path.
