# gatecli: let a covering tier reuse a covered tier's test result cache

A tier whose `covers` lists lower tiers executes their tests too, but it kept no `go test` result cache of its own.
A run of only that tier, such as `lym gate test --tier 2`, therefore reran every covered test that an earlier run of the same tree had already passed.

Now a tier that covers a tier with `test_cache: true` hands that tier's packages to the covered tier's own command and env.
`go test` then finds the results the covered tier's earlier runs kept, and only the other packages run under the covering tier's own command.

## What changes

- `runInvocations` in `internal/gatecli/tierrun.go` splits each invocation whose command holds `{test_targets}`.
  A package whose tests belong to exactly one covered caching tier, among the tiers the run executes, runs first under that tier's command, cache flag and env.
  Every other package, including any target that names no directory, stays with the covering tier's own command.
- A test function without `tiergate.Require` counts for every tier, so its package stays with the covering tier's own command.
- A covered tier takes a share only when its `test_cache` is true, its counter equals the covering tier's, and its command holds `{targets}` and `{args}`.
- The run does not split when it must start its tests: a `--no-carry` call, a call that runs live, a manual tier, the billed tier, or a `carry: false` tier.
- An invocation whose packages would all go to covered tiers runs unsplit under the covering tier's own command.
  This keeps anything else that command runs, such as a `go vet` step, covering those packages.
- `planTierRuns` in `internal/gatecli/tiers.go` carries each covered tier's declaration on the run as `coveredTiers`.
- The body of `runInvocations` moved into `runCommandStep` so one invocation can run several commands, each with its own env.
- `tierCommandEnv` now builds only the covering tier's env; a covered tier's share gets `numberedTierEnv` for its own number and tier.
- The `covers` description in `internal/gateslot/tiers.go` and `internal/gateslot/template.yaml` now reads "whose tests its run executes too".
  The `test_cache` description there states the split and its conditions.
  `internal/gatecli/doc.go` documents the same.

## Design decisions

- The split is per package, not per test: `splitCachedCovered` assigns whole packages, and a package mixing tiers stays with the covering tier's own command.
- A covered tier's own command, flags and env run its share, so its cache entries are the ones its own runs write.
  No new cache key is introduced.
- `mustStartTests` now also counts a tier's own `NoCarry` as a reason to run with `-count=1`.
  Before, only a live call, a manual tier and the billed tier did.
  Check that this matches the documented `--no-carry` behavior for tiers you run.

## To check

- `cachedCoveredTiers` in `internal/gatecli/tierrun.go` admits a covered tier by its `{args}` and `{targets}` placeholders.
  A covered tier whose command lacks `{args}` must run inside the covering tier's command, as `TestRunInvocationsCoveredTierShares` pins;
  check that the condition there rejects it in every path.
- A real Finalize on a tree that an earlier tier0 gate already passed was not run.
  Run `lym gate test --tier 2` on such a tree and confirm the tier0 packages report cached results.
  No before and after timing was taken.

## Merge danger

The `internal/gateslot` changes are comments and the config template's text only.

**Door:** two-way
**Blast radius:** gatecli
