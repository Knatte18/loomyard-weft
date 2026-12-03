# Farm over a private network, with delta sends and in-lease budget reruns

A farm run now sends the farm a delta against a tree the farm already holds, instead of the whole worktree.
A hub's first run, and the first after a trim, still sends its whole tree once, packed.
No send size was measured.
A farm lease now hosts follow-up runs, so a farm attempt's budget re-run runs on the farm under the attempt's own lease.
`lym gate farm pair` can bind the hub's listener to one address, so the farm works over a private network such as Tailscale.

## Why

The farm serves the caller only on the home network.
Away from home the caller sits on a slower guest network or on mobile data, and each tier run sent about 19 MB of tracked files.
The farm also dials the caller, and the caller reaches the farm's SSH port, so both need a route that is not an open router port.

The farm protocol carried one run per lease, and `internal/gateslot/farmlease.go` ended the lease when its run returned.
The budget re-run after a farm attempt therefore released the lease and took this machine's tier slots.
It now runs on the farm, and adds no slot holder on either machine.

## What changes

- **Private network.**
  `lym gate farm pair --listen <address>` binds the listener to that address alone, and the farm is told that one address to dial.
  Without `--listen` the host of `gate.farm.listen` is kept, and `0.0.0.0` is used when neither names one.
  A pairing whose listen address this machine does not hold is refused and names the address.
  While the listener cannot bind its address, every tier run stays on the caller's machine.
  `docs/gate-farm.md` gains "Reaching the farm away from home" with the Tailscale pairing command.
- **Delta.**
  The farm keeps a store of tree objects per hub under its RAM root, and a grant names the trees the store holds.
  A run sends the tree of the worktree's commit as a pack of the objects the store lacks, then the files that differ as a tar stream.
  The paths the worktree lacks travel in `RunRequest.Removed`.
  No commit or history travels.
  A worktree whose commit or changes git cannot read is sent whole as a tar stream, as before.
  The packing and the change listing are in `internal/gitrepo/treepack.go`, the store in `internal/farmserve/treestore.go`.
  The stores count toward the farm's cache bound, and a trim removes a hub's store whole.
- **Follow-up runs.**
  A run that ends with a result no longer ends its lease.
  The farm empties the lease's run directory and keeps the slots until the caller cancels the lease or the connection ends.
  `farmlisten` relays each run a call sends under the lease, one after another, and `runFarm` calls `checkBudget` before `release()`.
  A run that ends without a result still ends the lease.
  After a farm attempt that gave no verdict, the whole tier run reruns on this machine with the caller's own settings.
  The budget re-run never moves to this machine: when it cannot run on the farm, it fails.

## Design decisions

- The protocol version moves from 5 to 6.
  `LeaseAnswer` gains `trees`, and `RunRequest` gains `base_tree`, `pack_bytes` and `removed`.
  A run that names no base tree keeps the whole-tree tar stream.
- `farmwire.MaxPackBytes` (1 GiB) bounds a pack, which the farm reads whole into memory.
- Tailscale is the first choice because it needs no router port, no dynamic DNS and no port forward from Windows into WSL2.
  A plain SSH port forward was weighed and is more work.
- The guest-network against home-LAN timing is not measured here.

## To check by hand

- The farm over a tailnet: pair with `--listen` and `--ssh` as in the new doc section, from a network other than the farm's.
  Run `lym gate status`, then a tier run, and compare its send time with a home-LAN run.
  None of this was run.
- `WorktreeChanges` in `internal/gitrepo/treepack.go` hashes every worktree file the tree holds.
  How long that takes on a large worktree is not measured.
- `runFarmAttempt` logs a failed `Delta` and falls back to the whole tree.
  A delta that stopped working would show only as larger sends, so compare a later run's send size with the first's.

## Merge danger

**Door:** one-way
**Blast radius:** farm
