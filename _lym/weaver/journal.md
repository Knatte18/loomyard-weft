## Batch 01-tailnet-status, attempt 1

Card 1 added lymnet/tailnet (status.go holds Read, Parse, Discovers, Dials, Admits; Node and Status are exported).
The module path is github.com/Knatte18/lymnet; Parse sorts peers by address and Dials sorts its result.
The card gate ran once after the card's work, before the commit; it passed and the commit has no later change.

Reads:
- `cmd/lym/networkmodule_test.go` lines 93-98: the networkLayerPackages and farmLayerPackages lists a new lymnet package is placed in
- `lymnet/spawn/spawn.go` lines 33-60: Command and OutputQuiet, the way a lymnet package runs a program
