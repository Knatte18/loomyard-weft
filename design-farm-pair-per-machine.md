# Farm pairing per machine, not per hub

`farm-pair-per-machine` · Task · feature, farm

Depends on: [`hub-view-panel-fixes`](design-hub-view-panel-fixes.md)

## Seen

The operator (2026-12-15): pairing a farm should hold per machine, not for each hub.
The ssh key a hub offers the farm is its machine's, the same for every hub, yet `lym gate farm pair` records a key and packages per hub path (`Keys[hubPath]`, `Packages[hubPath]` in `internal/gatecli/farmmachine.go`),
so a hub on a paired machine counts as unpaired until it runs the pair command itself.

## Idea

Pair once per machine; every hub on it uses the pairing.
A hub only adds the packages its gate needs, on its first gate or through a verb of its own, and the setup script carries the union.