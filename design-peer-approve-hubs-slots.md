# lym peer approve always asks for hubs and slots, and shows the pairing code

`peer-approve-hubs-slots` · Task · bug, farm · draft

Depends on: [`farm-probe-wsl-only-on-wsl`](design-farm-probe-wsl-only-on-wsl.md)

## Finding

From `docs/research/peer-machines-live-trial.md` (c854015eb) and the operator's session on 2026-12-19:

- `lym peer approve neve` on Septim printed a plain `ok` with `default_slots: 2` and approved Neve for no hub.
  Neve's first `--host farm` call was then refused: `septim accepts no work for hub ... from peer neve`.
  Only a second approve with `--hubs <url> --slots 8` let work through.
- Neither of the first two approves showed a pairing code or a prompt; the third, after a revoke, did.
- The approved slot count sizes the farm's slot pool (1c88a7589),
  so a default of 1 or 2 slots would silently cut a farm that ran 8 gates to 1 or 2.
- There is no `lym version` verb, which every machine check of a peer trial reaches for.

## Change

- An approve that names no hub, at a terminal, lists the hubs the peer's offer names and asks which to admit, all by default;
  off a terminal it refuses, naming `--hubs`.
  A re-approve that would leave a peer with no hub refuses the same way.
- An approve with no `--slots` takes the machine's own slot capacity, the figure the farm sized its pool from before the peer link,
  and prints it in the prompt; record the chosen figure as a decision.
- Every approve shows the pairing code and asks for the yes, first approve and re-approve alike.
- Add `lym version`, printing the build and the release serial the machine holds.
- Prove each with rows in the existing table tests of `internal/peercli`.
