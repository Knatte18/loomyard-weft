```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for every caller, test, doc, stencil, rule and commit trailer that depends on it.

**Changes and what each affects**

1. **`farmDependencies` now returns three values, adding `toolchains`** (`internal/gatecli/farmchoice.go:249`).
   - Caller `placeTier` (`farmchoice.go:97`): updated.
   - `TestFarmDependencies` (`farmchoice_test.go:378`): updated.
   - `TestFailOnCarriedToolSkips` (`farmroute_test.go`): updated.
   - Its own doc comment (`farmchoice.go:247-252`): updated.
   - Covered.

2. **New field `placement.toolchains`, set only through the `place` closure in `placeTier`.**
   - Read in one place, `placeRun` (`farmroute.go:256`): covered.
   - The direct `e.placed` call in `TestPlacedWeighing` (`farmchoice_test.go:309`) builds a local placement, which never reads `toolchains`: covered.

3. **`runFarm` takes a new `toolchains` parameter** (`farmroute.go:374`).
   - Its only caller, `placeRun`, is updated.
   - The doc comment line was added (`farmroute.go:360`).
   - The `runFarm` doc at `farmroute.go:369` ("A test that skipped for a program the farm run carries fails the pass instead") stays correct, because "carries" now follows `farmPrograms`.
   - Covered.

4. **`farmPrograms` takes `toolchains` and no longer reads `cfg.Farm.Toolchains`** (`farmroute.go:548`).
   - Its callers, `runFarm` (`:414`) and the test (`farmroute_test.go:327`): updated.
   - Its doc: updated.
   - The failing line's way forward (`farmroute.go:585-587`) still fits.
   - `farmSetupPackages` (`farmssh.go:145`) still reads `cfg.Farm.Toolchains` on purpose. The setup script installs libraries for every configured language, whatever the dependencies, so it is not part of this change.
   - **Not covered:** package doc `internal/gatecli/farmdoc.go:225-226` (finding 1).
   - **Not covered:** user doc `docs/gate-farm.md:309-310` (finding 2).
   - Covered: `docs/overview.md:1240-1243` and `docs/typescript-hub.md:254-255`. Neither describes which skips fail a pass, and both describe provisioning, which the diff leaves alone.
   - Covered: `docs/languages.md:115` (only says that the config key names farm languages).
   - Covered: stencil `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:17` speaks only generically of "a program the farm run carries" and stays correct.

5. **Commit messages and departures** (`bd378f35`).
   - No `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: no test assertion was loosened, since the existing rows were kept and only gained the new column.
   - A `Root-Cause:` trailer is present. Whether it names the real defect belongs to code-correctness and the handler.
   - The directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".

6. **Repository rules.** I found no PATTERN entry the diff violates.
   - `PATTERN-test-only-code`: no function used only by tests was added.
   - `PATTERN-file-length`: both files grow by a few lines only.
   - `PATTERN-config-key-names`: `gate.farm.toolchains` appears only in a comment in `farmroute.go:547`. It is written in full, as `&lt;module&gt;.&lt;dotted path&gt;`, so it complies.

**Findings**

1. **MEDIUM, consistency.** `internal/gatecli/farmdoc.go:225-226`
   - Problem: the package doc still says an upkeep pass fails when a test skipped for "the program of the hub's language, or of a language `gate.farm.toolchains` names".
   - Why it is stale: after the diff, a configured language whose dependencies the request left out adds no program, so such a skip stands.
   - Evidence: `farmdoc.go:225-226` against `farmroute.go:545-548` and `farmroute.go:161`.

2. **MEDIUM, consistency.** `docs/gate-farm.md:309-310`
   - Problem: the user doc still says a farm skip fails the run for "the toolchain program of the hub's language, or of a language `gate.farm.toolchains` names".
   - Why it is stale: it does not say that a language whose lock file could not be read or sent counts as not carried. It also says nothing near lines 300-302 tying "carried" to the dependency read.
   - Evidence: `docs/gate-farm.md:309-310` against `farmroute.go:545-548`.

Outside this lens, for the handler: the failing line's way forward (`farmroute.go:586`) names "a toolchain this machine's farm listener could not read" as the cause. That matches the farm runner, which builds PATH from the listener's `Provision.Extras` (`farmlisten/socket.go:243`, `farmserve/runner.go:117,155`), not from the request's dependencies.

**Tool calls**
- grep across the repository's md, go and yaml files for the carried-program and `gate.farm.toolchains` wording: to find docs and stencils the manifest did not list.
- Read `docs/languages.md:110-120`, `farmroute.go:580-592` and a grep of `pattern/PATTERN-gate-farm.md`: to check the hits from the first call and the failing line's wording. The pattern grep returned nothing.

I created no throwaway repositories.
