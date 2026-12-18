# The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join

`peer-service-pairing` · Task · feature, farm, docs, heddle, pattern · running · Plan-Burler-Review · plans ahead of peer-start-root-steps

Decision record: [Sketch](decision-peer-service-pairing.md)

Depends on: [`peer-start-root-steps`](design-peer-start-root-steps.md)

Filed from the Sketch `farm-own-boundary`.

Takes: The Sketch's decision record, peer-start-root-steps' peer service mode, setup record, policy and offer SSH destination, and lymnet-farm-layer's job stand-in. Code facts the record does not state: offer tokens are MakeOffer and ReadOffer in peerengine offer.go (73, 104), with ensurePeerKey :157 and requireTrust :139; no Go file reads tailscale today; the release push is farmlisten/update.go (FrameReleasePush) to farmserve push.go (takeReleasePush :161, verifyPushed :90) and release.go's releaseStore, with lymrelease Install at install.go:48; the glossaries are internal/heddleengine/glossary.md and glossary-core.md.
Delivers: D12 whole but the offer SSH destination peer-start-root-steps builds: the tailscale status reader, the listener on tailnet addresses alone with the UserID and tag checks, the WSL listen and fill-in of the dialled address, the offer exchange with hubs and packages, the pending store with its caps, expiry and marked keys. D13 whole: approve from the pending offer, the pairing code, the one yes on a terminal, the release-key pin, offers with no release key. D15 whole: `lym peer join`. D16 whole: the peer service pushing and installing releases. D17's paths kept and tested. D3's hub facts reader, its stand-in and the contract test with both halves, lymnet-farm-layer having built the job half's stand-in. D2's admission of the peer service in farmwire's route test. D18 whole: docs/gate-farm.md, docs/overview.md and both glossaries. PATTERN-peer-join.
Exports: Discovery, the pending store and the offer exchange, run by the peer service mode in this part; the pairing code, called by `lym peer approve` in this part; the hub facts reader interface, implemented by cmd/lym on hubregistry and configengine and called by the peer service at each exchange and approval in this part; `lym peer join`, a cobra command of peercli; the release channel, run by the peer service in this part.

The part changes these packages:

- lymnet (about 2700 changed lines)
- internal/peercli (about 900 changed lines)
- cmd/lym (about 450 changed lines)
- docs (about 250 changed lines)
- internal/heddleengine (about 10 changed lines)
- . (about 10 changed lines)
- pattern (about 30 changed lines)
