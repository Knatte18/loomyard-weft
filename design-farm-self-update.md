# The caller brings the farm server up to its own build

`farm-self-update` · Task · feature, gate · draft

Decision record: [Sketch](decision-farm-self-update.md)

Depends on: [`farm-caches-modules`](design-farm-caches-modules.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-core-connect's frozen handshake and update frame shapes, farm-start-probes' --probe, farm-pair-bootstrap's start script and its kept previous binary. D7 whole but the frozen frames and --probe, which those parts built: the caller reading the build id of the lymfarm beside its lym at each connect and sending that binary when the ids differ; the pending update granting no new request of any caller; no grant to a caller of another build id; the write, --probe, keeping the old binary as the previous one and re-exec with the same pairings once no run is active; the previous binary kept until the new server has connected once; a new server whose start probes fail execing the previous binary; a failed probe leaving the farm down for that caller with the cause; at most one update per 10 minutes.
Delivers: A rebuilt lym on the caller updates the farm with no copy by hand, and a bad build never replaces a working server.
Exports: none beyond D7's behaviour.

The part changes these packages:

- internal/farmserve (about 800 changed lines)
- internal/farmlisten (about 350 changed lines)
- cmd/lymfarm (about 50 changed lines)
