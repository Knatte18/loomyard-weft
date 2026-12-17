# The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table

`farm-slots-from-approval` · Task · enhancement, farm, gate, config

Decision record: [Sketch](decision-farm-slots-from-approval.md)

Depends on: [`lymnet-farm-layer`](design-lymnet-farm-layer.md), [`farm-release-swap-back`](design-farm-release-swap-back.md)

Filed from the Sketch `farm-own-boundary`.

Takes: The Sketch's decision record and lymnet-farm-layer's farm server in lymnet. Code facts the record does not state: the pool is sized once at start from `-slots` (cmd/lym/farm.go:362 and :375, farmserve serve.go:146 DefaultSlots, newScheduler at serve.go:369); the handoff carries farmwire.Handoff{Slots} (handoff.go:54) and the entry forwards SlotsFlag (entry.go:157); handoff.go:183 drains and restarts a farm that offers fewer slots; gate.farm.slots is FarmSlotsKey in internal/gateslot/keynames.go:75, declared in gateslot/config.go:332 and :565 and template.yaml:102, read in gatecli pair.go, farmthrottle.go, farmssh.go, farmdoc.go and farmroute.go, and listed in configreg_test.go:299 and configcli_test.go; the move table is configengine.Spec.CrossMoves (internal/configengine/layers.go:112-133), applied by hubreconcile, with no entry for the key today.
Delivers: D14 whole: the server's pool is the sum of the policy's caps, read at every lease and resized live, its queue report carrying the current pool; the handoff carries no count and the start no longer drains for fewer slots; gate.farm.slots removed from every layer through a CrossMoves entry in gateslot's spec, never a silent drop; `lym peer approve` prints the sum of the caps beside the server's default count for its threads; gate.farm.tier_parallel and `lym gate farm throttle` unchanged.
Exports: The pool-from-policy sizing and the queue report's pool field, called by the farm server and read by gatecli's farm route in this part; the CrossMoves entry, applied by hubreconcile in this part.

The part changes these packages:

- lymnet (about 350 changed lines)
- internal/gateslot (about 120 changed lines)
- internal/gatecli (about 150 changed lines)
- internal/configreg (about 10 changed lines)
- internal/configcli (about 30 changed lines)
- internal/peercli (about 60 changed lines)
- cmd/lym (about 40 changed lines)
