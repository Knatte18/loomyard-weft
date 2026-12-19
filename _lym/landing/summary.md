# List tier run figures and the slowest tests in `lym gate report`

`lym gate report` now lists where test time goes, so work to cut it can start from the report
and a whole-tree timing can be read per tier and host without reading run records.

- `tier_runs` gives each tier run's tier, scope form, host, start, `wall_seconds` and `cpu_seconds`.
- `slowest_tests` lists per tier the slowest top-level tests, each with its package, elapsed seconds, host and start.

No new measuring run is added.
A `go-json` tier run's record gains a `slowest_tests` field, filled from the output the run already reads.
Records written before this change have none,
so the report's list fills as new whole-tree runs are recorded.

The command's long help is shortened to fit its size limit; the package doc holds the fuller description.
The research study on tier times is marked as acted on for its first finding.

## Design decisions

- `slowest_tests` takes each package and tier from the newest whole-tree run that measured it,
  whichever host that ran on.
  A whole-tree run has scope form `all`, is no guard step and reuses no earlier pass.
  The list is capped per tier.
- A record keeps at most five tests of each package.
  A package's sixth-slowest test so never appears, even when it is slower than tests the report lists for that tier.
- A record keeps a package's slowest tests only when the package passed outside the test cache and ran whole.
  A guard step, a run that skips watched tests, and a run whose words after `--` filter the tests or change their cost
  keep none.
  Skipping held `//lym:only` tests does not stop the record.
- A package with a test skipped for a missing program or host capability is left out of the record,
  so a partial list does not replace an older complete one.
- `cpu_seconds` sums the record's `package_costs`, so it leaves out builds, `go vet` and packages that print no cost line.
  A row has no `cpu_seconds` when its record holds no package cost:
  a call outside a hub, a copies or checkout call, a call whose words after `--` filter the tests or change their cost,
  a guard step, a tier whose counter is not `go-json`,
  or a run in which no package that passed outside the test cache printed a cost line.

## To check by hand

- A package with a tool-skipped test must not have its slowest tests recorded as if it ran whole
  (`finishTierRun` in `internal/gatecli/tierrun.go`).
  The code drops such packages, but no test covers that.

## Merge danger

**Door:** two-way
**Blast radius:** `gatecli`
