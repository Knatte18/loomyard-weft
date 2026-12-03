# Reach the farm over a private network and send it only what changed

Three changes let the farm work away from home and keep its runs there.

## A lease hosts a follow-up run

A farm lease now outlives its run.
When a run ends with a result, the farm empties the run directory, keeps the directory and the slots,
and starts a further `RunRequest` of the same run id as a follow-up run in it.
The listener relays a follow-up on the same client connection, and `gateslot.FarmLease` keeps the connection open after a run with a result.
`runFarm` now calls `checkBudget` before it releases the lease, with a re-runner that runs through that lease.
So a farm run whose packages ran over the package budget is re-run alone on the farm, not on this machine.
The protocol version is 6.

## The listener serves one private address

`lym gate farm pair --listen <host>` binds the hub's listener to one address of this machine, such as its tailnet address.
A listener bound to one host answers there alone, so the farm is told that address as its one candidate.
A listener on the wildcard host is still reached at the host name and every non-loopback interface address.
When the written port is taken, pair keeps the written host and takes a free port on it, instead of widening to every interface.
`docs/gate-farm.md` gains the steps to reach the farm away from home over Tailscale, with no router port and no dynamic DNS.

## A run sends its base tree and the files that differ

The farm keeps a store of tree objects for each hub under its RAM root, and a grant names the trees the store holds whole.
A run sends the tree of the worktree's commit as a pack of the objects those trees do not reach,
then a tar stream of the files that differ from that commit, and names the paths the worktree lacks.
The farm checks the base tree out of its store, removes those paths, and unpacks the changed files over the tree.
No commit or history travels: the pack holds tree and blob objects alone.
A worktree whose tree git cannot read, or a request that would pass the frame cap, still sends the whole tree as before.
The stores count toward the farm's cache bound, a trim removes one store whole, and a start's sweep keeps them.
The new git calls live in `internal/gitrepo` (`treepack.go`): `HeadTree`, `PresentTrees`, `TreePack`, `WorktreeChanges`,
`TakePack` and `CheckOutTree`, beside `WriteFilesTar`.
The farm validates the base tree as an object name, bounds the pack, and removes only paths inside the tree
that have no `.git` component and run through no symlink.

## Design decisions

- The store holds trees, not commits, so what travels stays the tree the caller's worktree has: no history reaches the farm.
- The base is the tree of the worktree's HEAD commit.
  The farm's held trees, newest first and at most 16, only shrink the pack, so a store that was trimmed or never filled still works.
- A trim never runs while a run holds slots, so a store is never removed under a run that is checking it out.
- The measurement of a run over a guest network beside the home LAN (send time and total time) is not made here.
  The decision record's entry "septim-farm-trial measurement dropped from this task" files it as a later operator trial,
  since it needs the caller on another network and a running farm.

## Tests

- `gitrepo`: a commit's tree carried to a store by pack and checked out, with a smaller pack for the second commit and none for a held tree;
  the worktree's changed and removed paths, and their tar stream.
- `farmserve`: the tree store's checkout, held list and removal by a trim;
  removing paths and unpacking over a tree, and the refusal of a path outside the tree.
- `farmlisten`: a follow-up run on the slots of its lease, with a queued lease granted only after the release.
- `gatecli`: the budget re-run under the held lease; farm candidates and listen address picks for one bound host.

## Merge danger

**Door:** two-way
**Blast radius:** farm
