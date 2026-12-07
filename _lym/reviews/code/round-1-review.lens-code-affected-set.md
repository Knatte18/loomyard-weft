```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I listed what reads or describes it and whether the diff left that consumer right.

**Per change: the affected set and whether it is covered**

- **`checkoutRedFirstCall.buildInWorktree` (new build in the worktree)**
  - Rule documents: `pattern/PATTERN-gate-slot.md` and its holder list in `internal/gateslot/doc.go:98-101`. Not covered: the new build holds no slot and is not on the list.
  - `internal/envconfig/template.yaml:3` promises the build env layering. Not covered: the new build uses a different env.
  - Docs `docs/python-hub.md`, `docs/typescript-hub.md` and `internal/gatecli/doc.go` describe the build. Covered, apart from the case where the hub declares no build (finding 4).
- **The JUnit reader's `junitResults.cases` and `failedSuites`, and the new `junitSuite` fields**
  - Readers are `judgeCheckoutRun` and `judgeTypeScriptRedFirst`; the existing Python judge uses only the old fields. Covered.
- **Renaming `pythonRedFirstCall` to `checkoutRedFirstCall.runPython`, and removing `linkVirtualEnvironments` and `nodeTiers`**
  - A search of the repository found no remaining references. The test `redfirstpython_integration_test.go` is updated. Covered.
- **`planTierRuns` clearing `SharedBuild` in a checkout**
  - Readers are `buildsFirst`, `buildPlan` and build-only runs, which all read `run.tier.SharedBuild`. Covered.
  - `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs` was moved to the dotnet scoper, and `tiers_test` gained rows. Covered.
  - `docs/languages.md` and the `langtable` field comment are updated. Covered.
- **`langtable` `RedFirstTypeScriptCheckout` and the typescript row's `red_first`**
  - The `redFirstKinds` registry, `langtable_test`, and the kinds table in `docs/languages.md` are updated. Covered.
- **`TiersValue` opening with a `- language:` line**
  - `loom-block-plan-cards` and the plan overview block: covered, since the overview names the line.
  - `loom-rubric-plan-review`, `weaver-template-batch` and `webster-body-implementer`: the line reaches these too, which is harmless.
  - `loomcli/wiring_test.go:1339` and `webstercli/wiring_test.go:879` assert a `- tier0:` prefix. They break only if their fixture sets a scoper; I did not confirm whether it does. That is the gate's to report.
  - `contracts/specs/loom-plan-spec.md:62` (default `go`) stays consistent.
- **Red-first texts in `darn-template-write`, the darn recipe, the `loomshed` and `shedrecipe` docs, `overview.md` and `template.yaml`**
  - A search for "neither go nor dotnet" and "does not read it yet" finds nothing left outside `_lym` and `.lym`. Covered.
  - The `lym gate red-first` Long help keeps an unchanged line that is now wrong for TypeScript (finding 3).
- **Commit messages**: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. None is required.
- **Declared PATTERN changes**: the directive declares none.

**Findings**

1. **BLOCKING, design.** `internal/gatecli/redfirstcheckout.go` `buildInWorktree` (diff 005, lines ~487-506) runs the hub's `gate.build` without holding any `internal/gateslot` slot.
   - Its own comment says "It runs outside the gate's slots".
   - `pattern/PATTERN-gate-slot.md` says "A gate build or test runs only holding `internal/gateslot` slots, in one of the places below". The places are a tier run or a listed non-tier holder.
   - `internal/gateslot/doc.go:98-101` lists the holders, and this build is not among them.
   - The effect: an `npm ci` and `tsc`, or a venv build, runs beside the hub's other gate work and is not counted against the slot limit.

2. **MEDIUM, design.** The same `buildInWorktree` (diff 005, line ~498) sets `cmd.Env = os.Environ() + renderBuildEnv(step)`.
   - It does not go through `gateEnv` (`internal/gatecli/run.go:979-986`), which removes the strand name, trace id and prebuilt variables, adds the hub env module's entries, and turns the build servers off.
   - `internal/envconfig/template.yaml:3` documents that a `gate.build.env` entry beats a name in the hub env, which beats the inherited environment. This build gets no hub env layer at all.
   - So the same `gate.build` behaves differently here than in `lym gate test` (`build.go` `runBuild` takes `env` from the execution).

3. **LOW, consistency.** In `internal/gatecli/redfirst.go`, the Long help line left unchanged next to the diff's edits (diff 005, line ~139) still says "A test that does not build or import on the base counts as failing there."
   - Under the new typescript-checkout kind that is not always true.
   - `docs/typescript-hub.md`'s bound, and D10, say a file that fails to load and that vitest records neither as a test case nor as a failing suite reads unjudged.

4. **LOW, consistency.** `ensurePackages` (diff 005, lines ~462-466) exits 1 when the worktree holds no `.venv` or `node_modules` and the hub declares no `gate.build`. Before this change, Python red-first still ran without a `.venv`.
   - `docs/python-hub.md` (diff 004, added lines 147-150), `docs/typescript-hub.md`'s Red-first section and `internal/gatecli/doc.go` (diff 005, line ~18-19) describe only "a build that fails, or that makes no such directory".
   - None of them names the no-build-declared refusal, which now hits a Python hub with no `.venv` and no `gate.build`.

**Tool calls**

1. Grep for stale replaced texts and removed symbols: needed a whole-repository search for leftover references.
2. Grep for plan-language mentions and `TiersValue` tests: needed to find consumers of the new rendered line.
3. Grep of the `gateslot` doc holder list and of `python-hub.md`'s red-first lines: needed the slot-holder list and the doc's unchanged context.
4. Read of the `gateslot` doc's red-first paragraph and a search for stale unjudged texts: needed to check those descriptions.
5. Read of the `loomcli` and `webstercli` wiring tests and the `gateslot` holder paragraph: needed to see the tests that assert the rendered tier prefix.

I created no throwaway repositories.
