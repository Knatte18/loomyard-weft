# Cleanup's temp sweep removes trees owned by a subordinate id

A test that runs an own-user farm store in a user namespace leaves a directory owned by a subordinate id, mode 0700, when it is killed before its cleanup runs.
That directory sits inside a dead run directory under the shared `/tmp/lym-<uid>` root.
The user can neither list nor empty it, so every `lym cleanup --apply` on the machine failed in its temp segment until someone removed the tree by hand.

The temp segment now removes such a tree itself.

- `lymtemp.Root.SweepRemovingDenied` sweeps like `Sweep`.
  A dead directory whose removal is still denied permission, after the existing owner-writable pass, goes to a remover the caller supplies.
  The directory counts as removed when the remover succeeds.
  When the remover fails, its error joins the denial in the report's failure.
  Any other removal error never reaches the remover.
- The cleanup verb's remover runs `unshare --map-auto --map-root-user rm -rf -- <dir>` and logs the spawn.
  As root of a namespace that maps the user's subordinate ids, `rm` may remove what those ids own, which is the same mapping the farm tests use in their own cleanup.
  Off Linux the remover returns `errors.ErrUnsupported`, so the denial is reported as before.

## Design decisions

- The fallback lives in the cleanup verb, not in `lymtemp`.
  `lymtemp` imports only the standard library and the lock package and starts no process.
  The sweep every process runs at start keeps its plain `Sweep` and never spawns `unshare`.
- Only a permission denial reaches the remover, and only for a directory the sweep already judged dead.
  So the namespace removal never touches the root itself or a live run directory.
- The cleanup tests already sweep through a stand-in that finds nothing, so they no longer depend on what other runs left in the shared root.
  This change leaves that alone and fixes what `lym cleanup --apply` does on the machine.
- The own-user farm tests are unchanged: the store's subordinate-id owner comes from the farm server's confinement, which the tests exercise as it is.

## To check by hand

`TestRemoveSubordinateTreeRemovesATreeTheUserCannot` builds a real subordinate-id tree and skips on a host that maps the user no subordinate ids.
On such a host the namespace removal is untested.

## Merge danger

**Door:** two-way
**Blast radius:** cleanup
