# farm: size the slot pool from approved caps and retire gate.farm.slots

A farm server's run slots now come from one place: the `--slots` caps the farm machine approves its peers with.
The pool is their sum.
Before, the caps did not size the pool.
A server took its count at start, from the hub setting `gate.farm.slots`
or else two per 16 hardware threads and at least one,
so the setting could hold the farm below the approved slots.
The thread count no longer sizes the pool, which may now be smaller or larger than that old default.

## What changes

- The farm server reads the peer policy at every admission and Hello and resizes its pool while running.
  A raised cap also reaches that peer's requests already waiting.
  A shrunk pool leaves granted runs their slots and grants nothing new until enough of them end.
- The queue report carries the pool, and `lym gate status` shows it as the farm's slots.
- `lym peer approve` returns `pool_slots` beside `default_slots` (two per 16 hardware threads, at least one) and `threads`,
  with a `pool_note` when the pool exceeds the threads.
- A handoff carries no slot count.
  A farm start no longer drains and restarts a running server to get more slots; a handshake version change still does.
- `lym gate farm pair` no longer reports `farm_slots`.
- `gate.farm.tier_parallel` and `lym gate farm throttle` are unchanged.

## Design decisions

- The sum is never capped at the machine's threads.
  Approving more is the operator's choice, so it is named and not refused.
- The config move table gains a `Drop` entry (`CrossMove.Drop`), and `yamlengine` a matching "dropped" outcome.
  Every reconcile uses it to remove `farm.slots` from the hub base, worktree and local files and from run settings,
  and says so.
- No reconcile touches a machine file.
  `farm.slots` is therefore also a retired machine key: a machine file holding it loads,
  with a warning once per process naming `lym config gate --layer machine --unset farm.slots`.
  `PATTERN-config-layers` is updated to describe the drop entry.
- The protocol version goes from 16 to 17.
  `-slots` and `Handoff.Slots` stay on the wire for earlier builds, and a new server ignores their counts.

## To check

- `leaseSlots` in `lymnet/farmserve/scheduler.go`: an empty pool (no approved peer, or a missing or unreadable policy)
  must not clip a queued request to 0 slots and so grant a run with no slot.
  A request now asks for at least one slot; confirm that this holds for every path that sets a queued count.

## Merge danger

**Door:** one-way
**Blast radius:** hub

Reconcile deletes `farm.slots` from hub config files, and reverting the commit does not restore the values.
