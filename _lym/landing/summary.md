# gate: rerun only the tests a farm run skipped, not the whole tier

A passing farm run in which a test skipped for a program not on the farm's PATH ran its whole tier again on this machine.
On a Go hub, one test needing `uv` or `node` was enough to send every tier1 and tier2 call that included `internal/gatecli` or `internal/farmserve` back to the hub machine in full.
That kept the hub machine loaded while the farm stood idle.
A test that skipped on the farm for a missing host capability was not noticed at all.
An example is `TestArea`, which needs Landlock ABI 9.
So a farm pass that left such a test unrun read the same as a pass on a host that ran it.

## What changes

- The `go-json` counter counts a skip as a tool skip when its reason names Landlock or the user bus,
  as well as when it says a program is not on PATH.
- A passing farm run with tool skips stands for its other tests.
  Once the farm lease is released, only the skipped tests run on this machine.
  They are narrowed to their packages, and selected by top-level name after the run's own `{args}`.
- A line names every moved test:
  `gate test: tier1 skipped 1 test for a missing program or host capability (first ...) on the farm machine septim; running only those tests on this machine: <pkg> <Test>, ...`.
  The moved tests' log joins the tier's record.
  A failure of theirs, or of the build they need, fails the tier.
- When the moved tests cannot take slots or start here, the farm's pass keeps its skips and is not carried to a later call.
- A test that skips here too is named as this machine's skip, with a way forward that covers a capability as well as a program.
- A tier whose counter kind cannot select tests, or whose command takes no targets or no `{args}`, is still rerun whole, as before.
- An upkeep call with no `--host` keeps its rule: the skips stand on the farm, named.
  A skip for a program the farm run carries still fails the run.
- Because a capability skip is now a tool skip, a local pass in which such a test skipped is no longer carried to a later call either.

## Design decisions

- **`uv` and `node` on the farm need no code.**
  `gate.farm.toolchains` already sends this machine's toolchain of each listed language.
  Python's uv-managed CPython travels with `uv`, and the typescript row's Node distribution with `node` and `npm`.
  A Go hub whose tests run them lists `python` and `typescript` there.
  `docs/gate-farm.md` now says so, along with the uv-managed CPython the hub machine needs when its prime has no `.venv`.
  This hub lists only `dotnet`, and setting the key is a hub config change outside this diff:
  `lym config gate --set farm.toolchains=[dotnet,python,typescript]`, then `lym gate farm pair`.
- **Test selection is a counter-kind field.**
  `counterKind.selectTests` returns the words that select tests by name, and only `go-json` sets it.
  The rest of the move reads only that field, so no language is hard-coded.
- **Top-level names only.**
  A skipped subtest moves its whole top-level test, since `-run` matches each level of a test path apart.
- **The narrowing reuses `narrowToPackages`**, the budget re-run's narrowing, which also turns the test cache off.
- **Capability skips are matched by two words**, Landlock and the user bus, in `missingCapabilitySkip` beside `missingToolSkip`.
  A broader rule, such as moving every skipped test, would also move each test that a tier gate skips by design.

## To check by hand

- The move has been seen only against a scripted farm, in the new row of `TestFallbacksOverAScriptedFarm`.
  On a live farm, check that a tier1 call including `internal/gatecli` with `uv` missing on the farm prints the move line,
  and runs only `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` on the hub machine.
- `missingCapabilitySkip` matches any skip line that names Landlock or the user bus.
  Check that no test skips with those words for a reason the hub machine shares, which would move it for nothing.

## Merge danger

**Door:** two-way
**Blast radius:** gate
