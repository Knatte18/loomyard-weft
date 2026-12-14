# Let callers of different lym builds share one farm

`farm-two-machine-builds` · Task · bug, farm, gate

Depends on: [`lang-rust-row`](design-lang-rust-row.md)

## Seen

On 2026-12-14 the hub miqp on OSL46 paired with the farm on Septim, which Neve's hubs already use.
Its first `lym gate test --host farm` ran locally:
the farm connection dropped three times within seconds, and the lease was refused with
`the farm on septim takes no run of this hub: the farm runs lymfarm build 864791131161 and this hub's is build 18e26e08163b`.
Each hub's listener sends the farm its own machine's `lymfarm` when the farm's build id differs (`internal/farmlisten/update.go`),
so two machines whose `lym` builds differ take turns swapping the farm's binary,
and each machine's runs go to the farm only while its build is the one running there.
Hubs on one machine never meet this, since they share one binary.

## Idea

A farm serves callers of more than one build at once, or keeps one build that every caller's protocol accepts,
so machines that update `lym` at different times share a farm without swapping its binary back and forth.
