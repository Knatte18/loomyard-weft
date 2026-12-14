## Batch 01-prime-of-hub, attempt 1

PrimeOfHub now lives in internal/hubgeom/primeofhub.go, with its error texts unchanged.
internal/loomcli has its own primeOfHub, which takes a *lymcwd.Location and is unrelated.
The card gate ran tier0 only, so machinecli's and hubgeom's integration tests have not run.

Reads:
- `internal/hubgeom/primeofhub.go`: PrimeOfHub(hub string) (*lymcwd.Location, error), the resolver from a hub path to its prime
