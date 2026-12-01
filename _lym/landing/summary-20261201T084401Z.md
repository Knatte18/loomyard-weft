# Stop: one link per gate call needs a hub config change, not code

This change makes no repository edit.
The repository already has the mechanism the entry asks for, so a hub configuration change delivers it.

## Finding

`gate.tiers.<tier>.covers`, defined in `internal/gateslot/tiers.go`, lets one tier's run stand in for lower tiers.
A call drops a listed tier that a higher listed tier covers.
The `{test_targets}` narrowing, the guard step's coverage, the not-run line and the green records already count the covered tiers.
A tier whose `LYM_TEST_TIER` names a range, such as `0-2`, runs one `go test`, so each package is linked once per call instead of once per tier.

## Configuration change, applied to the hub's `gate.yaml`

- `tier1`: `covers: [0]`, `env.LYM_TEST_TIER: 0-1`.
- `tier2`: `covers: [0, 1]`, `env.LYM_TEST_TIER: 0-2`,
  command `go vet {targets} && go test -json {test_targets} {args}`, and `-timeout=20m` added to its `GOFLAGS`.

Calls listing tiers 0 and 1 run tier1 alone, and calls listing tiers 0, 1 and 2 run tier2 alone.
Calls listing tier0 alone keep tier0's test result cache.

## Design decisions

- Configuration only, no code: a conditional `covers`, applying only when the call also lists the lower tier, was not built.
  It would avoid the costs below but overlaps other work on the tier runner, and nothing shows those costs matter.
- Accepted costs: a call that lists only tier1 or tier2 also runs the lower tiers' tests of its packages;
  a merged run reports under its top tier, uses that tier's timeout and slots, and runs tier0's tests with `-count=1`.
- The `LYM_TEST_TIER` values must carry no inner quote characters:
  a value of `'"0-1"'` reaches the test binary with the quotes, which the tier parser rejects, failing every test of the tier.
  The hub file now reads `LYM_TEST_TIER: 0-1` and `LYM_TEST_TIER: 0-2`.

## Way forward

None in this repository; the configuration change above is already applied.

## Merge danger

**Door:** two-way
**Blast radius:** none
