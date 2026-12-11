# Report the Node distribution send to a farm that lacked it

An earlier trial ran a TypeScript hub's vitest tier on the farm,
but the farm already held the caller's Node version, so the send of a Node distribution was never seen.

`docs/research/ts-farm-node-dist-send.md` records a run that exercises it.
With Node `v22.23.5` from nodejs.org first on `PATH`, the farm listener logged that it sent the distribution to the farm,
which held only `v22.24.0` of Node, and the farm was provisioned 1.7 s later.
The vitest tier passed there, 9 of 9, on the first run.
No code changed.

The earlier report `docs/research/ts-farm-node-toolchain.md` is marked acted-on, and the research index lists both.

Design decisions:

- The one gate call ran from the sandbox hub's prime, since the vitest tier is configured there and not in this repository.
  The unpacked Node distribution stayed in a scratch directory of this worktree.
- The call started a new farm listener, because none was running in the sandbox hub.
  A listener already provisioning another Node version would have sent nothing; the report states this from the code, unexercised.

## Merge danger

**Door:** two-way
**Blast radius:** docs
