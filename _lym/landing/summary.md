# A covering gate tier reuses a covered tier's go test result cache

A tier that lists lower tiers in `gate.tiers.<tier>.covers` runs their tests inside its own command, with its own env and `-count=1`.
A package whose tests all belong to tier0 therefore never reuses the result a tier0 run kept,
and a landing gate that runs only tier2 reruns every such package even when an earlier gate already passed the same tree.

## What changes

- In a run of a covering tier, the packages that its `{test_targets}` keeps are split.
  A package whose tests belong to one covered tier alone, among the tiers the run executes, runs first under that covered tier's own command and env.
  This happens only when the covered tier sets `gate.tiers.<tier>.test_cache` and the call lets it cache.
  `go test` then sees the same cache flag and env a run of the covered tier sees, so it reuses that tier's cached result.
- The covering tier's own command takes the other packages in `{test_targets}`, and its `{targets}` stays the invocation's whole target list.
- A test function that opens with no `tiergate.Require` counts for every tier, so its package stays with the covering command.
- A covered tier is split off only when its command takes targets and it has the covering tier's counter.
- A run that must start its tests splits off nothing: a `--no-carry` or `--copies` call, a key with `reuse: false`,
  a `carry: false` or manual covering or covered tier, and the billed tier.
- When every package of an invocation goes to a covered tier, the covering command does not run there, and a stderr line says so.
- The covering tier's own packages keep `-count=1` unless that tier sets `test_cache` itself, so tier1 and tier2 tests stay uncached.

## Design decisions

- The split is per package, since `go test` caches one result per package.
  A package that holds tests of both tier0 and tier1 stays with the covering command, so no test runs twice.
- Runs sent to the farm are not split: the farm's run request carries one env for all its commands.
- No config reinterpretation ships.
  `test_cache: true` on a tier still means that tier's tests keep their results.
  What changes is that a covering tier now runs those packages as runs of the covered tier.
- A covering command whose packages all went to covered tiers is skipped, along with its other steps, such as `go vet`.
  On a whole-tree run the covering tier always keeps packages of its own, so this happens only in narrow scopes.
- The green-record fingerprint of the covering tier does not include the covered tier's declaration.
  A tier0 command change on an unchanged tree therefore does not stop a carried tier2 pass.
  That is unchanged from before: a tier2 pass already covered tier0 tests run under tier2's command.
- No timing figures are given: the saving depends on how many packages hold tier0 tests alone and on cache hits across runs.

## Tests

`TestRunInvocationsCoveredTierShares` in `internal/gatecli/testtargets_test.go` drives `runInvocations` over a module with a tier1 package, a tier0 package and a mixed package.
It checks four cases:
- the tier0 package runs under the covered command with `-skip=^tier0$`, and the rest run under the covering command with `-count=1`;
- a covered tier without `test_cache` splits nothing;
- a call that must start its tests splits nothing;
- an invocation of only tier0 packages runs no covering command and prints the stderr line.

## Merge danger

**Door:** two-way
**Blast radius:** gate
