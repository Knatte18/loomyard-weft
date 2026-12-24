# Find opted-in machines on the local network, and relay between two peers of one machine

`peer-lan-and-relay` · Task · feature, farm, heddle, docs · starting · Worktree-Create

Decision record: [Sketch](decision-peer-lan-and-relay.md)

Depends on: [`farm-starts-own-server`](design-farm-starts-own-server.md)

Filed from the Sketch `peer-one-opt-in`.

Takes: From peer-join-and-roles: the join over SSH, the key proof and the rules for a known name. From peer-carried-farm-runs: the connection that carries gate runs, releases and mail. From farm-starts-own-server: releases that travel over the links alone.
Delivers: D17: whole, with lym peer join <machine> of D1, D5 and D14, and the found machines in lym peer list.
D18: whole, with the flag --relay of D1, the relay shown in lym peer list, and what a block or a forget of a relay drops.
D16: the lines role and relay.
The local network code lives in lymnet/peerservice, so no new package joins the module's layer list.
Exports: The announcement and the introduction in lymnet/peerservice, called by its own service loop.
The flag --relay and the form lym peer join <machine>, called by the operator.

The part changes these packages:

- lymnet/peerservice (about 1050 changed lines)
- lymnet/peerengine (about 130 changed lines)
- lymnet/farmwire (about 40 changed lines)
- lymnet/farmcore (about 40 changed lines)
- internal/peercli (about 230 changed lines)
- internal/heddleengine (about 10 changed lines)
- docs (about 110 changed lines)
