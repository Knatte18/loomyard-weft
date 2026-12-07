# Declared counter kinds with vitest, and per-kind farm dependency dirs

## What changes

A hub's test tier can now count a vitest run.
To make room for it, the test counter becomes a declared concern.
The farm also gets shared dependency roots with a subdirectory per kind, which `uv-lock` moves to.

**Counter kinds are declared in `internal/langtable`.**
`go-json`, `vstest`, `pytest` and `vitest` are a closed set of `CounterKind`s.
Each kind's `Declaration()` states:

- the results format its tier reads (none, `trx` or `junit`) and whether that format is optional;
- whether it may keep a test cache;
- the facts farm placement needs: console counts, a results file that keeps the tier local,
  and a results file that allows one invocation only.

`internal/gateslot` validates a tier's `counter`, `results` and `test_cache` from the declaration (`checkTierCounter`).
Existing `counter` and `results` values keep their names and meaning; some refusal texts change.

**One registry in `internal/gatecli`.**
`counterKinds` is keyed by kind.
Each entry builds the counter, writes the words that ask the runner for its results file,
names the words a call may not give, and reads a finished invocation's results and exit code.
It replaces the per-counter switches, type assertions and comparisons.
pytest and vitest share one `junitCounter`.
Callers read `Tier.CounterKind()` and `Tier.ResultsFormat()` in place of the removed `gateslot` constants.

**The vitest counter.**
A `vitest` tier sets `results: junit`.
The gate opens its `{args}` with `--reporter=default --reporter=junit --outputFile.junit=<file>`,
and refuses a call's own `--outputFile` word.
An invocation over a narrowed share of a computed, base or card scope also gets `--passWithNoTests`;
a whole or explicit-target invocation never does.
Counts and failures come from the JUnit file through the existing `junit.go` reader.
A non-zero exit fails the run, and so does a missing or unreadable file.

**Farm wire and placement.**
`farmwire.RunRequest.JUnitResults` becomes `ResultsFormat` (`results_format`), and `ProtocolVersion` goes from 11 to 12.
`farmcore.RunFacts` carries the declared placement facts in place of `VSTest` and `JUnitResults`,
so `RunBar` names no counter.

**Farm dependency directories belong to the dependency kind.**
`internal/lymdirs` names a farm dependency root (`deps`, under the RAM root)
and a hub fetch root (`fetched`, under the hub's farm directory).
A kind that keeps files there uses a subdirectory named after itself.
`uv-lock` does, as `deps/uv-lock` and `fetched/uv-lock`; `go-sum` and `nuget-lock` keep their existing cache directories.
uv-lock's server `settings` now set `UV_FIND_LINKS`, in place of the python row's `run_settings`.
Wheel-named shared code gets neutral names: `DependencySource.FetchRoot`, `farmFetchRoot` and `itemHeldParts`.
The farm removes the old `pythonwheels` directory as it starts,
and the hub removes its old `wheels` fetch root before it fetches, so those wheels are fetched again once.

## Design decisions

- **Counter kinds are declared in Go, not in `languages.yaml`.**
  A hub's tier names a counter kind; a language row does not.
- **`results` is optional for `vstest` alone.**
  A `vstest` tier without it keeps its console counts and still goes to the farm.
- **vitest output is recorded from the real tool.**
  `testdata/junit/sources.txt` names the recordings and tool versions, and `testdata/vitestsuite` produces them.
  A test file that fails to load is recorded as a failed testcase, so the run reads red.
  A `--passWithNoTests` run that finds no test writes a JUnit file with zero tests and exits 0.

## Tests

- `TestLoadConfig_TierCounterRulesComeFromTheDeclarations` (`internal/gateslot`) drives every declared counter kind
  through matching and mismatched `results` and through `test_cache`.
- A farm run of a `vitest` tier uses a stand-in command that needs no Node, and counts the recorded JUnit file
  it sends back (`internal/gatecli/farmattempt_integration_linux_test.go`).
- The vitest counter reads the recorded passing, failing and load-error files,
  and a call's own `--outputFile` word is refused.
- A Python farm run sends its wheels into the `uv-lock` directories
  (`internal/gatecli/farmpython_integration_linux_test.go`).

## To check by hand

- `TestVitestJUnitContract` (`internal/gatecli`) runs a real vitest.
  It skips when Node or npm is not on `PATH`, or vitest is not in npm's local cache,
  so check that it ran rather than skipped.
- Check the farm rules `internal/gatecli/farmdoc.go` gives for vitest.
- Check the counter row of the Kinds table in `docs/languages.md`.
- Check the `TestLoadConfig` rows in `internal/gateslot/config_test.go` that assert a tier's decoded `results`
  and `test_cache`.
  The diff removes the `results: trx` refusal row for a command with no `{args}`.
- Check the `share` expectations of `TestPlanTierRuns` in `internal/gatecli/tiers_test.go`.

## Merge danger

**Door:** one-way
**Blast radius:** gate

The wire format another binary reads changes: a hub and a farm on different protocol versions refuse each other,
so a revert has to be deployed on both ends.
The change also deletes the old wheel directories on the hub and the farm.
A revert does not restore them; their wheels can only be fetched and sent again.
