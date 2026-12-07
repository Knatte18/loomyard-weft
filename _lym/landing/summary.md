# gate: rerun only the tests a farm run skipped, not the whole tier

A passing farm run in which a test skipped for a program not on the farm's PATH ran its whole tier again on the hub's machine.
On a Go hub, one test needing `uv` or `node` was enough to send each tier1 and tier2 call that included it back in full.
That kept the hub machine loaded while the farm stood idle.
A test that skipped on the farm for a missing host capability, such as a Landlock ABI, was not noticed at all,
so a farm pass that left it unrun read the same as a pass on a host that ran it.

Closes #420

## What changes

- The `go-json` counter counts a skip as a tool skip when its reason names Landlock or the user bus,
  as well as when it says a program is not on PATH.
- A passing farm run with tool skips stands for its other tests.
  Once the farm lease is released, only the skipped tests run on the hub's machine,
  narrowed to their packages and selected by name with `-run`.
- A line names every moved test, and the moved tests' log joins the tier's record.
- The tier fails when a moved test fails, when the build it needs fails, or when it cannot take slots or start.
- A test that skips on the hub's machine too is named as that machine's skip.
- A tier whose counter kind cannot select tests, or whose command takes no targets or no `{args}`, is still rerun whole.
- An upkeep call with no `--host` still lets the skips stand on the farm, named.
- A skip for a program the farm run carries now fails any call whose skipped tests could be moved, and nothing is moved.
  Before, only such an upkeep call failed on it, and other calls reran the tier whole on the hub's machine.
  So once `python` and `typescript` are listed in `gate.farm.toolchains`, a `uv` or `node` skip on the farm fails the tier.
- A pass in which a test skipped for a missing capability, on the farm or locally, is no longer carried to a later call.

## Design decisions

- **`uv` and `node` on the farm get documentation, not code.**
  `gate.farm.toolchains` already sends the hub machine's toolchain of each listed language,
  so a Go hub whose tests run `uv` or `node` lists `python` and `typescript` there.
  `docs/gate-farm.md` now says so.
- **Test selection is a counter-kind field.**
  `counterKind.selectTests` returns the words that select tests by name, and only `go-json` sets it.
- **Top-level names only.**
  A skipped subtest moves its whole top-level test, since `-run` matches each level of a test path apart.
- **Capability skips are matched by two words**, in `missingCapabilitySkip`.
  Moving every skipped test would also move the tests a tier skips by design.
- **The moved tests run once.**
  A resource shortage, runner crash or slice-pressure stop among them fails the tier with no further rerun,
  and a timeout reads as `failed`.

## To check by hand

- The move has run only against a scripted farm, in `TestFallbacksOverAScriptedFarm`.
  On a live farm without `uv`, check that a tier1 call including `internal/gatecli` prints the move line
  and runs only the skipped tests on the hub's machine.
- Sending `uv` and `node` is only documented (`docs/gate-farm.md`):
  LoomYard's own `gate.farm.toolchains` lists `dotnet` alone, so its farm still lacks both unless installed by hand.
  To set it, run `lym config gate --set farm.toolchains=[dotnet,python,typescript]`, then `lym gate farm pair`.
- `internal/gatecli/run.go` is just under the 1000-line file cap; check that a merge does not push it over.
- `internal/gatecli/tierrun.go` is at its `cmd/lym/filelength_test.go` ratchet entry; check that a merge does not grow it.
- `missingCapabilitySkip` matches any skip reason that names Landlock or the user bus.
  Check that no test uses those words for a skip that moving it cannot help.

## Merge danger

**Door:** two-way
**Blast radius:** gate
