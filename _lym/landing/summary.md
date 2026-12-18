# Size the farm's pool from approved caps; retire gate.farm.slots

A farm server's pool of run slots is now the sum of the caps its machine approves its peers with.
The hub-side `gate.farm.slots` count is retired.
That count, set as a machine override on the hub's machine, capped a farm below the slots its peers were approved for.
The server also sized its pool once at start, so an approval made while it ran changed nothing.

## What changes

- **Pool from the policy** (`lymnet/farmserve`, `lymnet/peerengine`).
  `Policy.Pool()` and `Record.Pool()` return the sum of the approved peers' caps, a cap below 1 counting as 1.
  The server sizes its scheduler from the policy at start.
  Every admission and every Hello reads the policy again and calls the new `scheduler.resize`,
  so an approval that raises a cap grows the pool with no restart.
  `resize` clips each queued request to the new pool again,
  and an admission gives the admitted peer's queued requests its current cap,
  so a request that waited under a cap an approval has since raised is granted.
  Granted runs keep their slots when the pool shrinks, and nothing new is granted until enough of them end.
  The Hello's `Slots` is the pool.
- **Queue report** (`lymnet/farmwire`).
  `QueueReport` gains `Pool`, the farm's whole slot count.
  A policy recheck sends a new report when the pool changes.
  `ProtocolVersion` goes from 16 to 17, since the message's shape changed.
- **Handoff and start.**
  A start sends no slot count, and a running server no longer drains for a start that names more slots.
  It drains only for another handshake version.
  `Handoff.Slots` and the `-slots` serve flag stay in the frozen part, because older builds send them.
  A newer server ignores both.
  The farm entry no longer passes `-slots`.
  `Options.Slots` and `Options.NamedSlots` are gone.
- **Hub side** (`internal/gatecli`).
  `lym gate farm start` no longer restarts a connected farm because it offers fewer slots.
  `lym gate farm pair` drops its `farm_slots` line and field.
  The placement trace logs `farm_pool` beside `farm_slots`.
- **`lym peer approve`** (`internal/peercli`) returns three new fields:
  - `pool_slots`, the sum of the approved caps;
  - `default_slots`, the count that suits the machine's hardware threads (`farmserve.DefaultSlots`);
  - `threads`.

  When the sum passes the machine's threads it adds a `pool_note` saying so.
  The approval is still made, since such a sum is the operator's choice.
- **Config** (`internal/configengine`, `internal/configsync`, `internal/configreg`, `internal/yamlengine`, `internal/gateslot`).
  `CrossMove` gains a `Drop` form, and `CrossMove.Leaves` maps each leaf of a Drop entry to the empty path.
  `yamlengine.MoveKeys` and `MoveBetween` drop a key mapped to the empty path, with the outcome `MoveDropped`.
  The gate spec's move table holds `{Module: gate, Key: farm.slots, Drop: true}`.
  Every reconcile therefore removes the key from the hub base, worktree and local files, and from run settings,
  and reports each removal as a dropped key.
  The key is gone from the template and `FarmConfig`, and it is retired as `CategoryMachine`.
  A machine file that still sets it still loads.
  `LoadConfig` then warns once per process and file, naming `lym config gate --layer machine --unset farm.slots`.

## Design decisions

- **Machine files keep the key.**
  The config-layers rule says no reconcile reads, rewrites or removes a machine file.
  So the drop entry covers the hub base, worktree and local layers.
  On machine files the key is retired instead: the file loads with a warning and no loader reads the value.
  This narrows the requirement to remove the key from every layer, machine layers included.
  The drop form widens the change into `configengine`, `configsync` and `yamlengine`.
  The config-layers background now describes drop entries.
- **Frozen fields stay.**
  `Handoff.Slots` and `SlotsFlag` belong to the frozen handshake part.
  A newer server ignores them instead of removing them, so mixed builds still decode and restart each other.
- **`gate.farm.tier_parallel` and `lym gate farm throttle` are unchanged.**
  Their help text now names the farm machine's approved slots where it used to name `gate.farm.slots`.

## Tests

- `scheduler_test.go` has three new cases:
  - a raised pool grants a request that was waiting;
  - a lowered pool keeps the runs already granted;
  - a queued request larger than the lowered pool is clipped and then granted.
- The scheduler's queue reports carry `Pool`.
- `TestSocketWithAFarm` drives a real server at pool 1.
  It rewrites the policy to cap 2 and checks that the next report shows pool 2 and that the waiting lease is granted.
- `TestHandoff`: a start of the same handshake version with a larger `-slots` joins without a drain;
  another handshake version still drains.
- `TestPoolSumsTheApprovedCapsWithACapBelowOneCountingAsOne` covers `Policy.Pool` and `Record.Pool`.
- Config: `yamlengine` move rows for `MoveDropped`.
  A hub-wide reconcile row drops `gate.farm.slots` and keeps the other farm keys.
  A run-settings row drops it too, and a gate config row loads a machine file that still sets it.
- The pairing test asserts the handoff carries no count, and the approve test asserts the new fields.
- Integration tests now take each farm's slots from a policy cap.

These tests were updated but not run in this session; the verify run on the committed tree runs them.

## Merge danger

**Door:** one-way
**Blast radius:** farm
